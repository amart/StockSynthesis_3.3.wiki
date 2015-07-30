# Starter file

SS begins by reading the file STARTER.SS. Its format and content is as follows. Note that the term COND in the Typical Value column means that the existence of input shown there is conditional on a value specified earlier in the file. Omit or comment out these entries if the appropriate condition has not been selected.

Typical Value | Options | Description
------------- | ------- | -----------
#C this is a starter comment | Must begin with "#C", then rest of line is free form | All lines in this file beginning with "#C" will be retained and written to the top of several output files
DataFilename.DAT | DataFilename.DAT | Filename of the data file
ControlFilename.CTL | ControlFilename.CTL | Filename of the control file
0 | _Initial parameter values_: 0=use values in control file; 1=use ss3.par after reading setup in the control file | Don’t use this if there have been any changes to the control file that would alter the number or order of parameters stored in the SS3.par file. Values in SS3.par can be edited, carefully
1 | _Run display detail_: 0=none other than ADMB outputs; 1=one brief line of display for each iteration; 2=fuller display per iteration | With option 2, the display shows value of each logL component for each iteration and it displays where crash penalties are created
1 | _Detailed age-structured report in REPORT.SSO_: 0 = omit catch-at-age for each fleet and cohort; 1 = include all output | 
0 | _Check-up_: 0=omit; 1=write detailed intermediate calculations to CHECKUP.SSO during first call | This output is largely unformatted and undocumented and is mostly used by the developer.
0 | X | X
1 | X | X
1 | X | X
1 | X | X
1 | X | X
8 | X | X
10 | X | X
2 | X | X
0.0 | X | X
-1 | X | X
-1 | X | X
2 | X | X

long table goes here
