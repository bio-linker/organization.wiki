## TLSH

TLSH stands for Trend Micro Locality Sensitive Hash.

From their GitHub page (https://github.com/trendmicro/tlsh):
> "TLSH is a fuzzy matching library. Given a byte stream with a minimum length of 50 bytes TLSH generates a hash value which can be used for similarity comparisons. Similar objects will have similar hash values which allows for the detection of similar objects by comparing their hash values."

## Installing TLSH
Detailed installation instructions are listed at https://github.com/trendmicro/tlsh. `cmake` is required to install TLSH. To quickly install TLSH:
```bash
sudo apt install cmake
git clone git://github.com/trendmicro/tlsh.git
cd tlsh
bash make.sh
```

## An example
*Note that the hash strings below are shortened to make the output more readable*

Find all content downloaded from `http://danbif.au.dk/ipt/archive.do?r=algae` and download it into `algae/`:
```bash
$ mkdir algae
$ grep "http://danbif.au.dk/ipt/archive.do?r=algae" hasVersionHash.tsv | cut -f2 | cut -c15- | xargs -I % sh -c 'preston get --remote http://preston.acis.ufl.edu hash://sha256/% > ./algae/%'
```
13 different files were downloaded. Each is named by its content hash. Below are the files and their sizes:
```bash
$ cd algae
ls -lh | awk '{print "./"substr($9, 1, 5), "\t", $5}'
./
./175bd          291K
./1bd27          281K
./2ccd2          288K
./49585          288K
./5754b          281K
./6b2e0          288K
./79481          280K
./7e1c7          90K
./a8858          288K
./bc089          281K
./c5ccf          291K
./ce71f          281K
./e11fe          288K
```
Compute the TLSH output for each file. Below are the files and their TLSHs.
```bash
$ tlsh -r . | awk '{print substr($2, 1, 7), "\t", $1}'
./175bd          T1825423C0388B0E3AFF488B022C03D5705AC5DD3DDDC6EF199CBD6A661A69569CC85B2D
./1bd27          T1835423852E8351C3A8E44C52A6AF325247E41753E58363897F2C7DDBAC30F8C6E234B5
./2ccd2          T1AE54230616B67AEFD9B3A23F60192045B68EA1525FFDC382086443156F33B1DFB2D791
./49585          T14B54230616AA7BEFD6B3A23F50292045B68EE1525EFD82C2086443157F33B1DFB2D791
./5754b          T1185423466E8751C3A8E44C5296AF225287D81753E953738D7F2C7DDBEC30B8C6E220B5
./6b2e0          T16D54230616BA7AEFE6B3A33F60192041B69E91525EFD8382096403157F33B1DFB2D791
./79481          T1D154239B8541E77AFEFAD013521BBFF11CC063209A8EAA9B5EC491335914FE0441EE5E
./7e1c7          T1FE931261CF52ABE2FCF85831B5AB16324F661F239C23924DD5ACC106683A7D4744784F
./a8858          T19254230616AA7BEFD5B3A23F60292045B6CEA1525FFD8382086403156F33B2DFB1D791
./bc089          T17B5423488FA0D7EB6AF64635909101E14C5743BE8EBBF54D12E20469D7F7AD6CF2AE00
./c5ccf          T1EB5423C0388B0E36FF448B022C13D5715A89DD3EDCC6EB199CBC6B661B69569CC85B2D
./ce71f          T1775423466E8351C3A8E58C9296AF225247E81753E59373897F6C7DD7AC30F8C2E230B5
./e11fe          T16654230626B676EFD6F3A23F51192041BACEA1525AFD8382085407156F33B1DFB1D791
```
Now calculate the distance between each file according to their TLSHs. Below, the first two columns list file names, and the third column shows the calculated distance between them.
```bash
$ tlsh -r . -xref | awk '{print substr($1, 1, 7), "\t", substr($2, 1, 7), "\t", $3}' | head
./175bd          ./1bd27         198
./175bd          ./2ccd2         222
./175bd          ./49585         225
./175bd          ./5754b         207
./175bd          ./6b2e0         221
./175bd          ./79481         174
./175bd          ./7e1c7         345
./175bd          ./a8858         219
./175bd          ./bc089         215
./175bd          ./c5ccf         13
```
Uh oh! The distances above probably dont mean much since the contents were compressed. Let's unzip them and try again.
```bash
$ ls -p | grep -v / | xargs -I % sh -c 'unzip -p % > ../algae-unzipped/%.txt'
$ cd ../algae-unzipped/
$ tlsh -r . | awk '{print substr($2, 1, 7), "\t", $1}'
./175bd          T1755595F0DAAC09C612A627CB5EC72D0399477139443B6D537B9FA68D10EE92873BDD08
./1bd27          T1264595F1DAAC09C612A627CB5EC62D0399477136443F6D533B9FA68D10EE92873BDD08
./2ccd2          T17D5595F1DAAC09C622A627CB5EC62D0399477135443F6D533B9FA68D10EE92873BDD08
./49585          T14D5595F1DAAC09C622A627CB5EC62D0399477135443F6D533B9FA68D10EE92873BDD08
./5754b          T1274595F1DAAC09C612A627CB5EC62D0399477136443F6D533B9FA68D10EE92873BDD08
./6b2e0          T1565595F1DAAC09C622A627CB5EC62D0399477135443F6D533B9FA68D10EE92873BDD08
./79481          T1CE4595F1DAAC09C612A627CB5EC62D0399477139443F6D533B9FA68D10EE92873BDD08
./7e1c7          T12DD453B62BBE0A973BA761DE0F8B2543FD45425B8467BD827097574C40AEC7C93A8C4C
./a8858          T1F65595F1DAAC09C622A627CB5EC62D0399477135443F6D533B9FA68D10EE92873BDD08
./bc089          T1994595F1DAAC09C612A627CB5EC62D0399477136443F6D533B9FA68D10EE92873BDD08
./c5ccf          T10A5595F0DAAC09C612A627CB5EC72D0399477139443B6D537B9FA68D10EE92873BDD08
./ce71f          T1D04595F1DAAC09C612A627CB5EC62D0399477136443F6D533B9FA68D10EE92873BDD08
./e11fe          T11F5595F1DAAC09C622A627CB5EC62D0399477135443F6D533B9FA68D10EE92873BDD08
```
At a quick glance, it looks like all of the files have near-identical TLSHs, except for 7e1c7. Let's compute distance again.
```bash
$ tlsh -r . -xref | awk '{print substr($1, 1, 7), "\t", substr($2, 1, 7), "\t", $3}' | head -n20
./175bd          ./1bd27         8
./175bd          ./2ccd2         7
./175bd          ./49585         7
./175bd          ./5754b         8
./175bd          ./6b2e0         7
./175bd          ./79481         6
./175bd          ./7e1c7         244
./175bd          ./a8858         7
./175bd          ./bc089         8
./175bd          ./c5ccf         1
./175bd          ./ce71f         8
./175bd          ./e11fe         7
./1bd27          ./2ccd2         4
./1bd27          ./49585         4
./1bd27          ./5754b         1
./1bd27          ./6b2e0         4
./1bd27          ./79481         3
./1bd27          ./7e1c7         234
./1bd27          ./a8858         4
./1bd27          ./bc089         1
```
Nice! The distance between 7e1c7 and all other files (only 2 shown here) is high, while the distances between those other files are low. Let's look at the actual differences between files.

Let's compare two of the similar files:
```bash
diff -y --suppress-common-lines 175bd* c5ccf* | wc -l
4
```
Only 4 lines differ. They are:
```bash
$ diff -y --suppress-common-lines 175bd* c5ccf*
         packageId="72b3e03d-1d27-4848-bd17-d48f673e0269/v1.1 |          packageId="72b3e03d-1d27-4848-bd17-d48f673e0269/v1.1
      2020-02-09                                              |       2020-01-20
            <citation>Skipper L (2017): Checklist of Danish A |             <citation>Skipper L (2017): Checklist of Danish A
          <dc:replaces>72b3e03d-1d27-4848-bd17-d48f673e0269/v |           <dc:replaces>72b3e03d-1d27-4848-bd17-d48f673e0269/v
```
It looks like the only bits that differ are metadata.

Now, between 7e1c7 and one of the other files, there are many more differing lines:
```bash
$ diff -y --suppress-common-lines 175bd* 7e1c7* | wc -l
37397
```
### Conclusion
As expected, TLSH produces hashes that result in small distances between similar files and bigger distances between less similar files. This experiment was certaintly not exhaustive; more comprehensive tests will need to be done to evaluate whether TLSH is an effective metric for finding potentially similar datasets and whether a threshold distance value can be found to decide when it's worth emplying more sophisticated algorithms for e.g. duplicate detection or entity resolution.