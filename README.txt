Crate to Chores 3D 1.0.0 - the Hale humanoid robot kit
=======================================================

Hale is a full-size humanoid robot kit you print, buy parts for and assemble yourself: 1.70 m tall, about 66 kg,
30 bought 48 V CAN-FD joint actuators, 40 and 30 mm aluminium tube bones in printed carbon-nylon brackets, two
6-drive tendon hands, a depth camera head, a safety board with hardware e-stops, and the complete software.

READ FIRST: no kit can do what a Tesla Optimus does out of the box, and this one has not been built yet. Nothing has
been printed, assembled or strength tested. The software has only run in the MuJoCo simulator. There it walks, takes
shoves, wipes a table and carries a box between both hands. One-hand grasping, putting the box down, stairs, getting
up and household chores still need your demonstrations and testing. Read SAFETY.txt before you buy anything.

Files
-----
Crate-to-Chores-3D-1.0.0.html     The app in one file: open it in any browser (works offline). Robot moving in the
                                   simulator, the kit in 3D, every part with its print settings and download, the
                                   21-step guide, the buy list, the software and the safety rules.
Crate-to-Chores-3D-1.0.0.apk      The same app for Android (package app.cratetochores.kit). Downloads save through
                                   Android's save screen.
crate-to-chores_1.0.0_all.deb     The same app for Debian, Ubuntu and Raspberry Pi OS: sudo apt install ./crate-to-chores_1.0.0_all.deb,
                                   then run crate-to-chores. Also installs the STL files and the software zip in
                                   /usr/share/crate-to-chores.
Hale-STL-files-1.0.0.zip          All 71 STL files (181 prints for one robot) with PRINT-SETTINGS.txt.
hale-software-1.0.0.zip           The robot software: unzip, pip install ./hale-software, python -m hale selftest.
PRINT-SETTINGS.txt                Material, layers, walls, infill, supports, size and hardware for every file.
SHOPPING-LIST.txt                 Everything that is not printed, with counts.
ASSEMBLY-GUIDE.txt                The 21 steps (0 to 20) as text.
SAFETY.txt                        The safety rules and how the robot stops.
TEST-REPORT.txt                   What was tested and what failed.
STL-CHECK-REPORT.txt              The check of every STL file.
Crate-to-Chores-3D-1.0.0-source.tar.gz   Everything used to make this release: software, CAD script, guide, app.
SHA256SUMS                        Checksums of the files above.

The Android app is signed with its own new key, so it installs beside the other apps in this project.
On a phone, files downloaded from a chat may arrive as .bin: rename them back to .apk, .zip or .html.
