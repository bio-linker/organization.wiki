2019-02-19

Title:
Pragmatic Approaches for Tools toAnalyze Biodiversity Datasets at scale.

Status:
early draft, semi-organized notes

# introduction 

[Preston](https://preston.guoda.bio) helps to track and monitor biodiversity datasets in existing networks such as GBIF, iDigBio, DataONE and BioCASe. In order to analyze the tracked datasets, an efficient transfer between Preston's data store a processing pipeline needs to be constructed. For analyzing individual datasets a combination of ```preston get``` with ad-hoc scripts using tools like ```jq```, ```sed```, ```awk```, ```unzip``` and ```grep``` might suffice. However, to analyze all the data (~260GB at time of writing), another approach is needed to perform analysis within acceptable time frames. One of such approach is the use [Apache Spark](https://spark.apache.org) as a processing engine. 

# Connecting Preston with Apache Spark

## Use Case 1: use dwca2parquet 

A work in progress exists that translates Darwin Core Archives to [Parquet](https://parquet.apache.org). Parquet is a columnar data format that was created to efficiently store structured data suitable for distributed computing. Project that contains dwca2parquet sits in https://github.com/bio-guoda/idigbio-spark 

Pros:
1. Uses meta.xml schema for column definitions
1. Easy to integrate across different dcwa due to schema merging


Cons:
1. Only usable for dwca
1. Only supports unpacked darwin core archives
1. Dwca need to be valid


## Use Case 2: Write tools to directly import datasets from Preston

Apache Spark supports writing from binary data formats. One way is to use SparkContext.binaryFiles(...) to get portable byte streams. Another is to implement a custom FileFormat (see ImageFile format [here](https://databricks.com/blog/2018/12/10/introducing-built-in-image-data-source-in-apache-spark-2-4.html)) and combine this with ```spark.read.format("your format").load(...)``` . 

The scala example below is using the binaryFiles to scan across all of Preston's data folder and extract lines the contents of the zip files, calculate the sha256 hashes of each of the lines, and write the result to a parquet file. Also see https://gist.github.com/jhpoelen/f9ae57c2034486971e022beb35c31511#file-calchashes-scala .  

```scala
import java.io.InputStream
import java.util.zip.ZipInputStream

import org.apache.spark.SparkContext
import org.apache.spark.input.PortableDataStream
import org.apache.spark.rdd.RDD
import org.apache.spark.sql._

import scala.io.{Codec, Source}
import scala.reflect.io.Streamable.Bytes
import scala.util.Try

case class ZipEntries(path: String, entry: String, lineNumber: Int, line: String)


  def calcHashes(paths: Seq[String], spark: SparkSession): Unit = {
    def extractLines(x: (String, PortableDataStream)): Iterator[ZipEntries] = {
      val open: InputStream = x._2.open
      val is = new ZipInputStream(open)
      Iterator
        .continually(Try(is.getNextEntry).getOrElse(null))
        .takeWhile({
          entry => {
            if (entry == null && is != null) is.close()
            entry != null
          }
        })
        .flatMap { entry =>
          Source
            .createBufferedSource(is)(Codec.ISO8859).getLines()
            .zipWithIndex.map(x => (entry.getName, x._2, x._1))
        }
        .map(entryLines => ZipEntries(x._1, entryLines._1, entryLines._2, entryLines._3))
    }

    import org.apache.spark.sql.functions._
    import spark.implicits._

    val binaryFilesSeq = paths.map(path => spark.sparkContext.binaryFiles(path))

    val binaryFiles = spark.sparkContext.union(binaryFilesSeq)

    val lines = binaryFiles.coalesce(1).flatMap(x => {
      println(s"reading ${x._1}...")
      val iterator = extractLines(x)

      new Iterator[ZipEntries] {
        override def hasNext: Boolean = Try(iterator.hasNext).getOrElse(false)
        override def next(): ZipEntries = iterator.next()
      }
    })

    val linesWithSha256 = lines.toDS().withColumn("sha256", sha2($"line", 256)).drop("line")

    println("saving...")
    linesWithSha256.write.mode(SaveMode.Overwrite).parquet("lines.parquet")
  }

  // uses hadoop-style path matching: "/home/preston/preston-norway/data/*/*/*/*/data"
  def calcLineHashes(path: String, spark: SparkSession): Unit = {
    // many files causes out-of-memory because all files are slurped into memory
    // attempt to split file batch in 256 bins
    val paths = Range(0, 16 * 16).map(x => "%02x".format(x)).map(x => s"$path/${x.substring(0, 1)}*/${x.substring(1, 2)}*/*")
    calcHashes(paths, spark)
  }
```

Some initial experiments of running this scripts against a large corpus of dwca suggest that the approach works for relatively small dwca zip archives. However, when larger zip files are used >>1 MB, more work is needed to tune memory usage. Source code comments in ```sparkContext.binaryFiles``` suggest (see [SparkContext note](https://github.com/apache/spark/blob/master/core%2Fsrc%2Fmain%2Fscala%2Forg%2Fapache%2Fspark%2FSparkContext.scala#L917)) that the method works well for small files, but "performance may cause bad performance" for larger files. For log details on run at Feb 2019, please see https://gist.github.com/jhpoelen/f9ae57c2034486971e022beb35c31511 .  

Pros:
1. reads directly from Preston data folder
1. able to leverage distributed processing of arbitrary (binary or text) files
1. allows to transform source data on the fly

Cons:
1. more work needed to support large files
1. not yet schema aware


