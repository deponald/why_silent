# Why playing your own music on the green channel of the silent disco.

## Description
Some existing GNU radio files for transmitting FM-modulated audio adapted to work with latest GNU radio version.


## Getting Started


For easy setup use the DragonOS distribution (https://sourceforge.net/projects/dragonos-focal) which has GNU radio and most popular SDR related software pre-installed.

### Load a project file and generate python code

Double clicking on of the supplied .grc file loads the file into GNU 
radio. Choose 'Run->Generate' (or press F5) to generate a python file. The enclosed files assume a bladerf SDR. If you use something else you need to change the Device arguments of the osmocom Sink module.    

### Execute the generated python code

Execute the generated python file by choosing 'Run->Execute' (or press F6). You can also start the generated python file from a command line. The transmission will not start until music is transfered into the FIFO stream.

### Playing music
The GNU radio files use a FIFO stream as audio source which needs to be created once with the following command:
```mkfifo ~/stream.fifo```

For playing music use ```mpg123``` the following way:
*  to play files: ```mpg123  -e s16 -r48000 -s ./warning-alert-this-is-not-a-test-141753.mp3  > ~/stream.fifo``` 
* to redirect an existing stream: ```mpg123  -e s16 -r48000 -s  https://stream.qmusic.nl/fouteuur/mp3  > ~/stream.fifo```

## Example Files
* *fm_tx_mono.grc*: fm mono signal with default transmit frequency 87 MHz.
* *fm_tx_stereo.grc*: fm stereo signal with default transmit frequency 87 MHz.
* *silent_disco_green_tx_stereo.grc*: fm stereo signal tuned to the silent disco green channel. Audio quality is not optimal and depends on mp3 characteristics and values of parameters: *deviation* and audio_gain 

## Acknowledgments

Inspiration, code snippets, etc.
* [Stereo FM transmitter using gnuradio](https://wiki.opendigitalradio.org)
* [WBFM Transmit](https://wiki.gnuradio.org/index.php/WBFM_Transmit)
