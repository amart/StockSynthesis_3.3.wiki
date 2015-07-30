# Starter file

SS begins by reading the file STARTER.SS. Its format and content is as follows. Note that the term COND in the Typical Value column means that the existence of input shown there is conditional on a value specified earlier in the file. Omit or comment out these entries if the appropriate condition has not been selected.

Typical Value | Options | Description
------------- | ------- | -----------
#C this is a starter comment | Must begin with "#C", then rest of line is free form | All lines in this file beginning with #C will be retained and written to the top of several output files
DataFilename.DAT | DataFilename.DAT | Filename of the data file
ControlFilename.CTL | ControlFilename.CTL | Filename of the control file
0 | Initial parameter values: 0=use values in control file; 1=use ss3.par after reading setup in the control file | Don’t use this if there have been any changes to the control file that would alter the number or order of parameters stored in the SS3.par file. Values in SS3.par can be edited, carefully
1 | Run display detail: 0=none other than ADMB outputs; 1=one brief line of display for each iteration; 2=fuller display per iteration | With option 2, the display shows value of each logL component for each iteration and it displays where crash penalties are created
1 | X | X
0 | X | X

[Long table]
