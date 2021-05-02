# tldr
This program requires at least 2 available output devices. This may be a virtual device or any unused audio device such as the "digital audio" device often provided with realtek sound cards. 

The program first polls all the available audio output devices on the target system. The user is prompted to select which device they want for input and output. 
- The "input" sound device is generally the default on the system to capture all outgoing audio, but not always
- The "output" sound device is the sound device you wish to play the fixed audio on

After this occurs, the program will open a loopback audio recording session on the selected "input" device. This will capture all of the audio that would normally be sent directly to the headphones.

At the same time, an audio playback session is opened on the desired output device, in this case the headphones. This playback session will run on a separate thread to facilitate realtime playback.

Audio is copied on the loopback thread into a vector. When that vector is full, the vector data is swapped to the output thread and then played back. The output thread will wait until the buffer is filled again by the loopback thread before playing audio. An arbitrary buffer size of 50ms was chosen to make realtime playback more smooth.

# A detailed explanation
This will be an explanation with provided references for how the entire project works piece by piece for anybody who is looking to create a similar project or is looking to understand how this project does what it does. This section will be broken into logical components to make searching easier.

## How is digital audio represented?
For the most basic uncompressed audio formats, generally something called <b>PCM</b> is used. PCM is a digital representation of an analog voltage which is provided at a specific sample rate. The sample rate is the number of measurements that are taken in a single second. For an audio file with a sample rate of 44100hz, 44100 samples of the voltage are taken every second. For a signed 16 bit PCM signal, the signal strength is represented as a 16 bit number. Meaning the maximum value is 32,767 and the minimum value is −32,768. Each sample contains a single 16 bit number for every channel. In the case of stereo that means one for left and one for right.

For a better understanding on how this process works exactly, I would recommend you do some research into [analog-to-digital converters](https://en.wikipedia.org/wiki/Analog-to-digital_converter) and [signal processing](https://en.wikipedia.org/wiki/Signal_processing). Those two things are in essence what this project is about.

Digital audio in win32api is represented in microsoft wave format, most often 32-bit PCM. This data is exactly the same as you would see represented in a `.wav` file, so you will be using a reference for that file format. I recommend [this reference](http://www-mmsp.ece.mcgill.ca/Documents/AudioFormats/WAVE/WAVE.html) for microsoft wave format, as it's very concise and provides the information needed on both the file format and the format used internally by win32api.

The 32 bit is a different representation of PCM, but in essence it represents the same thing. Instead of being a value between 32,767 and -32,768, it is a 32 bit float value between 1 and -1. distance from 0 represents a stronger signal in the same way that distance from 0 represents a stronger signal in 16 bit PCM. References on this are fairly impossible to find, as I found out when I was doing this project. However, functionally it works exactly the same as signed 16 bit PCM.

## Delving into madness - or how to understand win32api
I'm going to be completely honest here and say that I don't like win32api. Personally I think it's a gigantic plate of spaghetti and find even the simplest things difficult to interact with. However, interacting with win32api is essentially unavoidable as a programmer, so you have to learn how to read between the lines of the somewhat nebulous and ambiguous documentation provided by microsoft. This project interacts with the [windows core audio APIs](https://docs.microsoft.com/en-us/windows/win32/coreaudio/core-audio-apis-in-windows-vista), specifically WASAPI. Documentation for these APIs is somewhat difficult to navigate, so I will be linking to the relevant pages when required.

My advice for using compilers other than MSVC is - don't. Typically I work in a text editor like vscode with mingw and cmake on windows. However, MSVC performs a lot of implied linking and other functions specific to the windows API that you will have to manually perform on mingw and it will be incredibly frustrating because there's no documentation for just about any of it. When in rome, do as the romans do. Just use visual studio.

### Capturing audio
Opening an audio stream is a somewhat involved process requiring a lot of setup and a lot of cleanup afterwards. There is a full example on how to capture audio from a device on [this page](https://docs.microsoft.com/en-us/windows/win32/coreaudio/capturing-a-stream) which is the reference I used for this project. However, this only works for recognized audio input devices in windows. In order to actually capture audio from an output device you will need to follow the instructions from [this page](https://docs.microsoft.com/en-us/windows/win32/coreaudio/loopback-recording) which details the process of opening a device in loopback mode. If you are planning on implementing this yourself, read both of these pages very carefully, as they contain many traps you'll fall into if you're not careful.

Once the loopback audio stream is opened, this thread will run in an infinite loop copying data to a vector for playback.

### Playing audio
Opening an audio playback stream is very similar to opening an audio recording stream. [This page](https://docs.microsoft.com/en-us/windows/win32/coreaudio/rendering-a-stream) will provide an example of how to do so. There's nothing really special here, it's mostly working in reverse from capturing audio. Rather than reading from the shared buffer, you will be writing to it.

Once the audio playback stream is opened, it will run in an infinite loop that will wait for more data before writing it to the buffer.

## Mixing streams
The code for mixing streams is, believe it or not, the most simple part of this entire project. It seems like something that should be a lot more complicated than it is, but apparently not. In order to mix audio streams, the formula is `left channel + right channel / 2`. "But wait, it can't possibly be that simple" I hear you protest. As evidence, I'll provide the function that mixes the actual audio streams here:

```C++
void audio_capture::mix_streams(uint8_t* left_channel, uint8_t* right_channel)
{
    float left = 0;
    float right = 0;

    memcpy(&left, left_channel, sizeof(float));
    memcpy(&right, right_channel, sizeof(float));

    float mix = (float)((double)left + (double)right) / (double)2;

    memcpy(left_channel, &mix, sizeof(float));
    memcpy(right_channel, &mix, sizeof(float));

}
```

As you can see, all this function does is `left channel + right channel / 2` and then replace the values in both channels with that new value. Programming really is magic sometimes.

## Threading
This program necessitates threading because of it's realtime capture and playback requirement. This can be implemented in any way you wish, but I can't in any good conscience recommend using microsoft's threading interface because [oh my god](https://docs.microsoft.com/en-us/windows/win32/procthread/creating-threads).

Normally I would recommend using mingw's posix thread implementation as I find it a lot simpler and easier to use, however that is not available because we're using MSVC. [Modern C++ to the rescue](https://www.cplusplus.com/reference/thread/thread/). Hallelujah.

This project calls the playback function on a new thread which is detached, thus it will run until the program is killed. The main thread is the audio capture thread. Thread synchronization is done by using a shared mutex, this means that one thread will be locked until the other thread is ready. Unfortunately, since these threads run infinitely, the cleanup thread is never called. A better way to implement this may be to spawn a thread for the capture and playback functions, and use the main function to listen for an exit condition.