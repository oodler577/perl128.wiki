# Windows 10: stock VICE C128

1. Use the [official VICE download page](https://vice-emu.sourceforge.io/).
   Download the 64-bit GTK3 Windows ZIP (VICE 3.10 is the published stable
   version at the time of this guide; 3.7 is also available on the older
   Windows downloads page). Extract the complete ZIP into a folder, for
   example C:\VICE. Do not move the executable away from its ROM/data files.
2. From the [Perl128 release](https://github.com/oodler577/perl128/releases/tag/v0.03),
   download perl128.d71 (1571) or perl128.d81 (1581). The disk has all three
   PRGs, ASCII SEQ source, POD manuals and TAP fixtures.
3. Open x128.exe (search inside the extracted VICE folder if necessary).
   Do not use x64, x64sc, CP/M or C64 mode. Start with native BASIC 7.0 and
   the VIC 40-column window. No REU or network extension is required.
4. In VICE's Settings dialog, configure drive 8 as a 1571 for D71, or
   1581 for D81, with true drive emulation. Use File / Attach disk image /
   Drive 8 (menu wording can vary) to attach the downloaded disk.
5. At BASIC READY., type (without the prompts):

~~~basic
LOAD"PERL128.PRG",8,1
RUN
~~~

At the Perl128 prompt, type these commands individually:

~~~text
perl demo.pl Brett
perldoc -f print
prove -v basic.t
status
screen 80
~~~

Switch attention to VICE's VDC/80-column window. Try:

~~~text
perl demo.pl Brett
perldoc -f defined
prove -v basic.t
screen 40
~~~

Return attention to the VIC window. Type quit to go back to BASIC.
For standalone use, LOAD"PERLDOC128.PRG",8,1 then RUN, or
LOAD"PROVE128.PRG",8,1 then RUN. Enter -f print or basic.t respectively.
Type quit when done.

PowerShell alternative: adjust the executable and disk paths to your
extracted directories. The following uses the same standard options
as the Linux integration test, without autostart, so you type LOAD and RUN:

~~~powershell
& "C:\VICE\bin\x128.exe" -drive8type 1571 -drive8truedrive -8 "$env:USERPROFILE\Downloads\perl128.d71"
~~~

For a second drive, configure drive 9 as a 1581, attach perl128.d81,
and at the Perl128 prompt try:

~~~text
prove -v 8:basic.t 9:args.t
perl 9:demo.pl Brett
~~~

Keep the original suite disk on drive 8 during chaining. For D81 on drive
8 instead, use 1581 and the D81 path in PowerShell.

If a ROM error occurs, ensure the full VICE package was extracted and
matching legally supplied C128/drive ROMs are installed. No ROMs ship in
the Perl128 package. See [VICE's manual](https://vice-emu.sourceforge.io/vice_4.html).
The integration tests used stock Linux VICE x128 3.7.1; these Windows
steps describe the standard VICE UI, not a separately tested Windows build.

---
[Repository source for this page](https://github.com/oodler577/perl128/blob/main/docs/windows-vice.md) · [Wiki home](Home)
