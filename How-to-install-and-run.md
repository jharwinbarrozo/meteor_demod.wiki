### INSTALL meteor_demod   
NOTE: advisable to install in /usr so that you can access run meteor_demod in any terminal shell

`git clone https://github.com/dbdexter-dev/meteor_demod`   
`sudo apt-get install libncurses5-dev libncursesw5-dev`   
`cd meteor_demod`   
`make`   
`sudo make install`   
***
### Convert raw IQ from GQRX to wav   

NOTE for GQRX:  
* Receiver options should be 0.0000
* Tune frequency should be 137.100 for Meteor M2
* Modulation: Demod off
* Filter width: Normal
* AGC: Fast
* FFT size 262144, Rate 50fps, Time span Auto
* For Airspy R2, I/O configurations: input rate should be 2500000, decimation should 16, that will give you sampling rate of 156250ksps
* For other SDR like rtlsdr, I/O configurations should be like 1500000 (1.5M Input rate),  make sure that whatever decimation you set here  the sampling rate should always be above 100.000ksps. This is the bandwidth of the M2 signal. Decimation of 8 should be good enough for rtlsdr, that will give you 187.500ksps

**Now record the IQ using GQRX I/Q recorder until the pass is over or if the signal is no longer visible in the waterfall**  
the recorded i/q will be save in your home folder like this /home/yourname/gqrx_20201025_002813_137100000_156250_fc.raw

### Let's convert raw IQ to WAV file using sox:   
`sudo apt install sox`   
`sox -t raw -e floating-point -b 32 -c 2 -r 156250 gqrx_20201025_002813_137100000_156250_fc.raw -t wav -e signed-integer -b 16 -c 2 -r 156250 gqrx_20201025_002813_137100000_156250_fc.wav`   

_Note on the value of -r, should be same with your ksps rate when you recorded this iq. So for me, it's 156250, for rtlsdr with decimation of 8, -r should be 187500_

### Now we can demodulate the wav recording: 
NOTE:   
* The output will have .s file extension
* -m option qpsk for M2, oqpsk for MN2

`meteor_demod -O 8 -f 128 -m qpsk gqrx_20201025_002813_137100000_156250_fc.wav`   

***
### Install meteor_decoder:   
REQUIRES: FREE PASCAL to compile - http://www.freepascal.org/   
download https://sourceforge.net/projects/freepascal/files/Linux/3.2.0/   
install using including install.sh `sudo bash ./install.sh`   
install in /usr   

`git clone https://github.com/artlav/meteor_decoder`   
`cd meteor_decoder`   
`sudo bash build_medet.sh`   

`$HOME/meteor_decoder/medet `  

**COMMAND LINE OPTIONS:**  
Version 20190825-0   
Expects 8 bit signed soft samples, 1 bit hard samples or decoded dump input   
Image would be written to output_name.bmp   

Input:   
 -soft      Use 8 bit soft samples (default)   
 -h -hard   Use hard samples   
 -d -dump   Use decoded dump   

Process:   
 -int       Deinterleave (for 80k signal, i.e. Meteor M2-2, default - 72k)   
 -diff      Diff coding (for Meteor M2-2)   

Output:
 -ch        Make hard samples (as decoded)   
 -cd        Make decoded dump   
 -cn        Make image (default)   
 -r x       APID for red   (default: 66)   
 -g x       APID for green (default: 65)   
 -b x       APID for blue  (default: 64)   
 -s         Split image by channels   
 -S         Both split image by channels, and output composite   
 -t         Write stat file with time information   

Print:   
 -q         Don't print verbose info   
 -Q         Don't print anything   
 -p         Print loads of debug info   
 -na        Don't compress the debug output to a single line   

### Run meteor_decoder
NOTE:
* command line is using APID 64, 65, 68 check [this website](http://happysat.nl/Meteor/html/Meteor_Status.html) for latest status   
* Outputs a bmp in home folder with name meteor_capture.bmp   

`$HOME/meteor_decoder/medet ~/LRPT_2020_10_25-09_01.s $HOME/meteor_capture -72k -r 64 -g 65 -b 68`

### INSTALL meteor_rectify and its dependencies:   
Check first if you have pip install - `pip3 --version`   
if nothing appears, then install pip - `sudo apt install python3-pip`  
`pip3 install numpy`    
`pip3 install pillow`    
`cd $HOME`   
`wget https://raw.githubusercontent.com/jharwinbarrozo/meteor_rectify/master/rectify.py  `

### RUN:
`python3 $HOME/rectify.py $HOME/meteor_capture.bmp`





