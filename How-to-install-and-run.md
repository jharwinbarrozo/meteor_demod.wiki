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

Now record the IQ using GQRX I/Q recorder   

### Convert raw IQ to WAV file using sox:   
`sudo apt install sox`   
`sox -t raw -e floating-point -b 32 -c 2 -r 156250 gqrx_20201025_002813_137100000_156250_fc.raw -t wav -e signed-integer -b 16 -c 2 -r 156250 gqrx_20201025_002813_137100000_156250_fc.wav`   

### Now we can demodulate the wav recording: 
NOTE:   
* The output will have .s file extension
* -m option qpsk for M2, oqpsk for MN2

`meteor_demod -O 8 -f 128 -m qpsk gqrx_20201025_002813_137100000_156250_fc.wav`

  






