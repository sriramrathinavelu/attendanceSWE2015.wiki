This article talks about setting up ALIZE and LIA_RAL library for voice authentication in a Ubuntu 64 bit machine.

* Download **ALIZE 3.0** and **LIA_RAL 3.0** from http://mistral.univ-avignon.fr/download_en.html. 

* Download **LIA_SPKDet-System_GMM** and **LIA_SPKDet-Ivector** packages from http://mistral.univ-avignon.fr/doc_en.html. In fact this is a tutorial section and they have suggested five methods to do speech recognition. I have chosen first two for consideration because they seem to be popular choices in the literature _[IBM was using I-vectors for their voice authentication but citation needed]_ 

* Download SPRO package from the link http://www.irisa.fr/metiss/guig/spro/download.html

* Unzip/Untar all of the above packages

* create a symbolic link for target ALIZE3.0 with the name of link being ALIZE.

* Your directory structure would look like

<pre>
sriram@ubuntu:/space/itu/voice-auth$ ls -l
total 127756
drwx------ 10 sriram sriram     4096 Sep 22 13:00 01_GMM-UBM_system_with_ALIZE3.0
-rw-r-----  1 sriram sriram 95332428 Sep 22 12:18 01_GMM-UBM_system_with_ALIZE3.0.tar.gz
drwx------ 12 sriram sriram     4096 Sep 22 15:46 02_i-vector_system_with_ALIZE3.0
-rw-r-----  1 sriram sriram  4400385 Sep 22 13:01 02_i-vector_system_with_ALIZE3.0.tar.gz
lrwxrwxrwx  1 sriram sriram        9 Sep 22 15:29 ALIZE -> ALIZE_3.0
drwxr-x---  9 sriram sriram     4096 Sep 22 14:27 ALIZE_3.0
-rw-r-----  1 sriram sriram  2673756 Sep 22 13:31 ALIZE_3.0.zip
drwxr-x--- 13 sriram sriram     4096 Sep 22 15:30 LIA_RAL_3.0
-rw-r-----  1 sriram sriram 26045908 Sep 22 13:31 LIA_RAL_3.0.zip
drwxrwxr-x  6 sriram sriram     4096 Sep 22 23:10 spro-4.0
-rw-r-----  1 sriram sriram  1367492 Sep 22 16:28 spro-4.0.1.tar.gz
</pre>

* Change the Makefile in spro-4.0 folder to reflect the following change. [Go to line 90 in the makefile. you should see the line _LDADD = -lm -L. -lspro_. Change it to _LDADD = -L. -lspro -lm_

<pre>
sriram@ubuntu:/space/itu/voice-auth/spro-4.0$ diff Makefile Makefile.bkp 
90c90
&lt; LDADD = -L. -lspro -lm 
---
&gt; LDADD = -lm -L. -lspro 
</pre>

* Install ALIZE, LIA_RAL and spro libraries using configure, make and make install

<pre>
$ ./configure
$ make 
$ sudo make install
</pre>

* Most of the audio files are off extension .sph, whose significance am yet to understand, but you can convert them to other formats using the following library **sph2pipe_v2.5** available in the link https://www.ldc.upenn.edu/language-resources/tools/sphere-conversion-tools