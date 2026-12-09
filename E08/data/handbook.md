# Handbook of the rubber lab

Edition of 1 February 2025. Thirty short sections, H-01 to H-30.

## H-01 What this handbook is for
This handbook says how we mix, cut, test and report in this lab. It holds from 1 February 2025. What happens from day to day, and what the group meeting decides, is written into the lab journal. A decision in the journal holds from its date, also where this handbook still says something else. The handbook is revised once a year, in February.

## H-02 Compounds and names
Every compound gets a number in the order of mixing: C000, C001, and so on. A compound is natural rubber with carbon black as filler and sulfur as crosslinker; both amounts are given in phr. We cut three specimens from every compound. A test is named after its specimen: C017-2 is specimen 2 of compound C017. C000 is the unfilled reference compound; it was tested at 20 °C, like the literature data we compare it with.

## H-03 Mixing
Compounds are mixed on the two-roll mill, 300 g of rubber per batch. The order is: rubber first, then the carbon black in three portions, sulfur and accelerator last. The rolls stay below 70 °C. The mixing date goes into compounds.csv on the same day.

## H-04 Curing the sheets
Sheets are cured in the press at 150 °C for 20 minutes, in the 2 mm mould. After the press a sheet rests for at least 16 hours before specimens are cut from it.

## H-05 Time between mixing and testing
All three specimens of a compound are tested between 1 and 14 days after mixing. A sheet older than 14 days is not tested any more: mix the compound again.

## H-06 Cutting specimens
Dumbbell specimens are cut from the sheet with the die. The narrow part is 6 mm wide. Cut along the direction in which the sheet left the mill. Three specimens per sheet, numbered 1 to 3 from the left. Look at the cut edges with the magnifier: an edge with a nick is not tested.

## H-07 Conditioning
A specimen stays in the chamber at the test temperature for at least 10 minutes before the test starts. The time counts from the moment the chamber display has reached the test temperature. Tests at 23 °C need no conditioning.

## H-08 Thickness
Measure the thickness of the narrow part at three points with the dial gauge, which reads 0.01 mm, and write down the mean. Our sheets are about 2 mm thick. A specimen thinner than 1.7 mm or thicker than 2.3 mm is not tested. The width is not measured: it is the 6.0 mm of the die.

## H-09 Daily check
At the start of each test day, hang the 10 N reference weight on each machine. The display must show 10.00 ± 0.05 N. Note the check in the journal. If the reading is outside this range, do not test on this machine and tell the lab manager.

## H-10 When a test does not count
There are three cases, and no others. First: the specimen breaks outside the gauge marks, in a grip or at a shoulder. Then the values at break (stress at break, stretch at break) do not count; P3 of this test still counts, because the curve up to stretch 3 is not affected. Second: the specimen slips in a grip. Then the whole test does not count. Third: the daily check of the machine failed on that day (H-09). Then no test of this machine on this day counts, also when the failure was noticed only after the tests. A low or a high value alone is never a reason to drop a test. A test that does not count stays in the data files; the reason is written into the journal.

## H-11 Gauge length
The two gauge marks are 50 mm apart: L0 = 50 mm. When the sheet is too small for the long die, we use the short specimen with L0 = 25 mm. L0 is written into tests.csv for every test.

## H-12 Test speed
The crosshead moves at 500 mm/min in every test, at every temperature.

## H-13 Test temperatures
We test at 0, 23, 40, 60 and 80 °C. 23 °C is the temperature of the air-conditioned lab; all other temperatures need the chamber. Which specimen is tested at which temperature is fixed in the test plan before the compound is mixed.

## H-14 What the machine saves
During a test the machine saves the time, the crosshead displacement and the force five times per second. The export has three columns: time_s, displacement_mm and force_N. The force is rounded to 0.01 N, the displacement to 0.01 mm. There is one file per test, named after the test.

## H-15 Stretch, stress and the three quantities
Stretch is 1 + displacement / L0. Nominal stress is force / (width × thickness), with the thickness measured before the test. From each curve we report three quantities: P3, the nominal stress at stretch 3, in MPa; the stress at break, which is the highest nominal stress of the test, in MPa; and the stretch at break, the stretch at that point.

## H-16 Release value
A release value is the number we give to a customer for one compound and one quantity. It is the mean over the specimens of the compound that were tested at 23 °C and that count for this quantity (H-10). It needs at least two such specimens. With fewer, nothing is released: the compound is marked "retest". Tests at other temperatures never go into a release value.

## H-17 Slack in the grips
At the start of a test the specimen is not yet taut: up to 1.5 mm of crosshead travel can pass before the force rises. We do not correct for this slack.

## H-18 The two machines
Machines A and B are the same model, each with a 1 kN load cell and a temperature chamber. Both run tests at all temperatures.

## H-19 The journal
Each machine gets one journal entry for each day on which it runs tests: which tests ran, at which temperature, and anything unusual. Entries are written on the same day, in English or German. Meetings, deliveries and maintenance get an entry of their own.

## H-20 Grips
The pneumatic grips close with 5 bar. The specimen must sit straight, with both gauge marks between the grips. The grip faces are cleaned with isopropanol every Monday.

## H-21 Tests at 0 °C
For 0 °C the chamber is cooled with liquid nitrogen. Open the valve only with face shield and cold gloves. Conditioning as in H-07.

## H-22 Tests at 60 and 80 °C
Wear the heat gloves to change specimens. Keep the chamber door open as briefly as possible: after the door was open, wait until the display is back at the test temperature.

## H-23 Reference weight
The 10 N reference weight is kept in the drawer under machine A. Touch it only with the cotton glove. An outside lab checks its mass every two years; the next check is due in March 2026.

## H-24 Calibration of the load cells
The service technician calibrates both load cells once a year, in April. The certificates are kept in the lab.

## H-25 Retests
When a compound is marked "retest", new specimens are cut from the same sheet if the sheet is not older than 14 days. Otherwise the compound is mixed again and gets a new compound number. A retest specimen gets the next free specimen number, for example C017-4.

## H-26 How we write numbers
Stresses are reported in MPa with two decimals, stretches with two decimals, temperatures in °C without decimals.

## H-27 Data files and backup
The lab computer holds compounds.csv, tests.csv and one curve file per test. It is backed up to the university server every night at 02:00. Do not rename exported files by hand.

## H-28 Who decides
When H-10 leaves a doubt whether a test counts, the lab manager decides, and the decision is written into the journal. The lab manager signs every release value. Changes to our procedures are decided in the group meeting, on Mondays.

## H-29 Keeping specimens
Broken specimens are kept in labelled bags for six months and then thrown away. Left-over sheets are kept for three months.

## H-30 Standards
The shape of our specimens and the test speed follow ISO 37. The gauge lengths and the quantity P3 are our own choice.
