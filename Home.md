# GemDb38 wiki


There are additional required resources here, which are too large to upload to git:
`/labs/ngd-data/prodCentralDB/GemDb38/resources`

Also perl 5 is required and there are multiple modules that you need to have on your system.
You can point to my current $PERL5LIB, or copy these to your directory:
`export PERL5LIB=/home/tizatt/perl5/lib/perl5:/labs/ngd-data/prodCentralDB/GemDb/BuildAnnotationDb/lib:/labs/byron/tizatt/pgx/vcftools/share/perl5`


## Commands:

I currently run this on the 'diva' server (diva.tgen.org).  The databases are located on labdb01.tgen.org
### To run GemDb38 - 
`/usr/bin/perl5.16.3 /labs/ngd-data/prodCentralDB/GemDb38/GemDb38.PROD.pl`

This will run the program in the foreground and output log files to the default log directory.
To run in the background either use nohup, or 'ctrl-z' and 'bg;disown.

The runDir folder will inform whether there is an error with files that were inserted.  You will see a *.TOCLEAN file.
If this is the case run the following:

`pkill GemDb38; /usr/bin/perl5.16.3 /labs/ngd-data/prodCentralDB/GemDb38/GemDb38.PROD.pl clean=1`
       
Seeing a PROD.old.log file in the log directory will confirm that your files were inserted correctly.  You can doublecheck the database (see the GemDb38.PROD.conf.pm for which mongo port to connect to)
      
