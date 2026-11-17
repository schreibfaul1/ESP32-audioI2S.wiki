# audioI2S


This library decodes the most popular audio formats such as wav, mp3, aac, m4a, opus, flac and vorbis.
The **ESP32-S3** ,**ESP32-P4** or **ESP32-S31** can be used. Due to its lack of performance, the ESP32 has limited applicability for audio. PSRAM (minimum 2MB) is required. An external DAC is also required. DACs tested are PCM5102A, CS4344, PT8211 and MAX98357A. Other working I2C controlled DACS are AC101, ES8311, ES8388 and ES9083. The I2C Dacs require an additional library, which can be found in the "examples" folder.
The audio source can be WiFi, SD, SD_MMC, SPIFFS or FFat.
Ethernet is possible with an adapter (IP101, W5500, W32-ETH01), templates are also in the "examples" folder.
Playlists like pls, m3u, asx, m3u8 are recognized and played.

The Arduino IDE can be used, the partition scheme _Huge APP_ is required
VS Code with the pioarduino extension is more suitable. This means that Arduino can be compiled as a component and settings in the _menuconfig_ are possible. Recommended settings are expanding the RX buffer in lwip/TCP to increase the WiFi data throughput and lwip/set in PSRAM to increase the free heap.

##### Example in which the audio object is created during runtime with I2S port 1
````c++

//        #-----------+      +--------------+
//        |  DAC      |      |     ESP32    |
//        |       DIN +------+ DOUT         |
//        |      BCLK +------+ BCLK         |
//        |       LRC +------+ LRC          |
//        |       GND +------+ GND          |
//        |       Vcc +------+ 5V           |
//        |       SCK +------+ GND          |
//        +-----------+      +--------------+

#include "Arduino.h"
#include "WiFiMulti.h"
#include "Audio.h"

#define I2S_DOUT      4
#define I2S_BCLK      5
#define I2S_LRC       6

String ssid =     "**********";
String password = "**********";

Audio*  audio;
WiFiMulti wifiMulti;

void my_audio_info(Audio::msg_t m) {
    Serial.printf("%s: %s\n", m.s, m.msg);
}

void setup() {
    audio = new Audio(1);
    Serial.begin(115200);
    Audio::audio_info_callback = my_audio_info;
    Serial.print("\n\n");
    wifiMulti.addAP(ssid.c_str(), password.c_str());
    wifiMulti.run(); // if there are multiple access points, use the strongest one
    while (WiFi.status() != WL_CONNECTED) delay(1500);
    audio->setPinout(I2S_BCLK, I2S_LRC, I2S_DOUT);
    audio->setVolume(20); // default 0...21
    audio->connecttohost("http://bcast.vigormultimedia.com:8888/sjcomplflac");
}

void loop() {
    audio->loop();
    vTaskDelay(1);
}
````
##### Example with static audio object and SD_MMC
````c++
//        #-----------+      +--------------+
//        |  SD_MMC   |      |     ESP32    |
//        |        D0 +------+ D0           |
//        |       CLK +------+ CLK          |
//        |       CMD +------+ CMD          |
//        |       GND +------+ GND          |
//        |       Vcc +------+ 3.3V         |
//        +-----------+      +--------------+

#include "Arduino.h"
#include "Audio.h"

#define I2S_DOUT      9
#define I2S_BCLK      3
#define I2S_LRC       1
#define SD_MMC_D0    11
#define SD_MMC_CLK   13
#define SD_MMC_CMD   14

Audio audio;

void my_audio_info(Audio::msg_t m) {
    Serial.printf("%s: %s\n", m.s, m.msg);
}

void setup() {
    Serial.begin(115200);
    Audio::audio_info_callback = my_audio_info;
    pinMode(SD_MMC_D0, INPUT_PULLUP);
    SD_MMC.setPins(SD_MMC_CLK, SD_MMC_CMD, SD_MMC_D0);
    SD_MMC.begin("/sdcard", true);
    audio.setPinout(I2S_BCLK, I2S_LRC, I2S_DOUT);
    audio.setVolume(20); // default 0...21
    audio.connecttoFS(SD_MMC, "1.opus");
}

void loop() {
    audio.loop();
    vTaskDelay(1);
}
````

## public methods

**pauseResume**
````c++
bool pauseResume();
````
stops at the current position or continues playback
___
**connecttohost**
````c++
bool connecttohost(const char* host, const char* user, const char* pwd);
````
_host_ contains the target URL
optional: _user_ and _pwd_ for access authorization
___
**connecttoFS**
````c++
bool connecttoFS(fs::FS& fs, const char* path, int32_t fileStartTime);
````
_fs_ is the audio source, e.g. SD, SD_MMC, SPIFFS...
_fileStartTime_ is the start time in seconds (only works if the audio file contains the bitrate, which is the case for all newer files)
___
**connecttospeech**
````c++
bool connecttospeech(const char* speech, const char* lang);
````
_speech_ is the text to be read out
_lang_ is the language, like "en" or "de"
GoogleTTS is used for speech output
___
**openai_speech**
````c++
bool openai_speech(const String& api_key, const String& model, const String& input, const String& instructions, const String& voice, const String& response_format, const String& speed);
````
can only be used if there is an _api_key_ purchased through a subscription
https://developers.openai.com/api/docs/guides/text-to-speech
___
**setConnectionTimeout**
````c++
void setConnectionTimeout(uint16_t timeout_ms, uint16_t timeout_ms_ssl);
````
is the time to wait for the host's response.
_timeout_ms_ for unencrypted connections
_timeout_ms_ssl_ for encrypted connections
___
**setAudioPlayTime**
````c++
bool setAudioPlayTime(uint16_t sec);
````
only for audio files, jumps to the time position given in _sec_
___
**setTimeOffset**
````c++
bool setTimeOffset(int sec);
````
Jumps forward or backward from the current position by the amount specified in _sec_, only for audio files
___
**setPinout**
````c++
bool setPinout(uint8_t BCLK, uint8_t LRC, uint8_t DOUT, int8_t MCLK = I2S_GPIO_UNUSED);
````
specifies the GPIOs to which the DAC is connected.
DOUT of the ESP32 is DIN of the DAC.
Depending on the DAC used, 3 wires are required, often BCLK, LRC, DOUT (PCM5202A, PT8221) or MCLK, LRS, DOUT (CS4344)
___
**isRunning**
````c++
bool isRunning();
````
true if audio is playing, otherwise false
___
**loop**
````c++
void loop();
````
Must be placed in the Arduino loop and supplies the audio object with computing time.
There must be at least one vTaskDelay(1) between two loops so that other tasks can be started!
___
**stopSong**
````c++
uint32_t stopSong();
````
Stops playback and returns the current audio position in seconds.
___
**forceMono**
````c++
void forceMono(bool m);
````
May be useful if there is only one channel.
The average of the sum signal of both channels is formed.
___
**setOutputSampleRate**
````c++
void setOutputSampleRate(OutputSR_t sr);

audio.setOutputSampleRate(Audio::SR_ORIGIN); // sr is always the source-sr
audio.setOutputSampleRate(Audio::SR_44100);
audio.setOutputSampleRate(Audio::SR_48000);
````
Some devices connected to the I2S output expect a sample rate of 44.1KHz or 48kHz.
For all other devices, there is no advantage in setting this.




___ 
**setBalance**
````c++
void setBalance(float balance);
````
Valid values are -16.0 ... +16.0
The following applies -16...0 -> gain left channel -16dB...0 and 0...+16 -> gain right channel 0...-16dB
___
**setVolumeSteps**
````c++
void setVolumeSteps(uint8_t steps);
````
The default value is 21.
Some libraries for DACs with I2C control require other values, for example 64 or 100.
Valid values can be between 21 and 255.
___
**getVolumeSteps**
````c++
uint8_t getVolumeSteps();
````
Is simply the return value of the set steps.
____
**setVolume**
````c++
void setVolume(uint8_t vol);
````
The value can be between 0 and the set VolumeSteps.

<br>

|Volume	|   dB     |
|-------|----------|
| 0	| mute     |
| 64	| ≈ −40 dB |
| 128	| ≈ −16 dB |
| 192	| ≈ −5 dB  |
| 255	| 0 dB     |

_applies to 255 volume steps_
<br>
___
**getVolume**
````c++
uint8_t getVolume();
````
Returns the value set in setVolume();
___
**setMute**
````c++
void setMute(bool mute);
````
Mutes the output, does not change the volume value
___
**getMute**
````c++
bool getMute();
````
Mute return value
___
**getI2sPort**
````c++
uint8_t getI2sPort();
````
The ESP32 has two I2S ports. By default, port 0 is used, but can be set when creating the audio object `Audio audio(1);` This may be necessary if port 0 is occupied by another device (e.g. microphone)
___
**getFileSize**
````c++
uint32_t getFileSize();
````
Returns the size of the audio file regardless of the source.
___
**getSampleRate**
````c++
uint32_t getSampleRate();
````
The return value is the sample rate determined by the decoder, common values ​​are 22.05KHz, 44.1KHz and 48KHz
___
**getBitsPerSample**
````c++
uint8_t getBitsPerSample();
````
is for mp3, vorbis, aac, opus, always 16,
for flac 16 or 24
for wav 8, 16, 24 or 32
___
**getChannels**
````c++
uint8_t getChannels();
````
can be 1 or 2.
___
**getBitRate**
````c++
uint32_t getBitRate();
````
Reads the sample rate from the audio data and returns it. If this is not possible, the sample rate is calculated from the current file. This can take a few seconds.
___
**getAudioFileDuration**
````c++
uint32_t getAudioFileDuration();
````
This is the total playing time of the audio file - it is calculated from its length and the bit rate.
___
**getAudioFilePosition**
````c++
uint32_t getAudioFilePosition();
````
This is the current position of the read pointer on the file, regardless of whether the audio data comes from a local storage medium or from the network.
___
**setAudioFilePosition**
````c++
bool setAudioFilePosition(uint32_t pos);
````
Moves the read pointer to the specified position. This is only possible if the file is already playing.
Only returns true if _pos_ is within the audio block
___
**inBufferFilled**
````c++
uint32_t         inBufferFilled();
````
returns the number of stored bytes in the inputbuffer
___
**inBufferFree**
````c++
uint32_t inBufferFree();
````
returns the number of free bytes in the inputbuffer
___
**getInBufferSize**
````c++
uint32_t getInBufferSize();
````
returns the size of the inputbuffer in bytes
___
**inBufferStatus**
````c++
void inBufferStatus();
````
Writes the current status of the buffer to the serial terminal.
````
filled 77322, free 578028
writeSpace 65535, readSpace 65535
writePtr 473976, readPtr 396654
isEmpty 0, isFull 0
````
___
**setTone**
````c++
void setTone(float gainLowPass, float gainBandPass, float gainHighPass);
````
Equalizer: the values ​​can be between -12dB and +12dB.
The working frequencies are:
LP 500Hz
BP 1800Hz
HP 6000Hz
___
**setI2SCommFMT_LSB**
````c++
void setI2SCommFMT_LSB(bool commFMT);
````
false: I2S communication format is by default I2S_COMM_FORMAT_I2S_MSB, right->left (AC101, PCM5102A)
true:  changed to I2S_COMM_FORMAT_I2S_LSB for some DACs (PT8211), Japanese or called LSBJ (Least Significant Bit Justified) format
___
**getCodec**
````c++
int getCodec():
````
Return values: 0 NONE, 1 WAV, 2 MP3, 3 AAC, 4 M4A, 5 FLAC, 7 OPUS, 9 VORBIS
___
**getCodecname**
````c++
const char* getCodecname();
````
Example:
````c++
printf("%s" getCodecname());
````
___
**getVersion**
````c++
const char* getVersion();
````
Returns the current version of the audioI2S library.
___
**setVolumeCurve**
In some designs, the built-in volume curve is not the best choice. In such cases, you can insert your own curve, either
as a formula or as a table.
````c++
audio.setVolumeCurve([](float t) {
    return -60.0f + 60.0f * t * t;
});
````
``setVolumeCurve`` must be called before it is used for the first time, e.g. in ``setup()``
Return value should be between -60.0f[dB] ... 0.0f[dB]
___

## events
````c++
void my_audio_info(Audio::msg_t m) {
    switch(m.e){
        case Audio::evt_info:           Serial.printf("info: ....... %s\n", m.msg); break;
        case Audio::evt_eof:            Serial.printf("end of file:  %s\n", m.msg); break;
        case Audio::evt_bitrate:        Serial.printf("bitrate: .... %s\n", m.msg); break; // icy-bitrate or bitrate from metadata
        case Audio::evt_icyurl:         Serial.printf("icy URL: .... %s\n", m.msg); break;
        case Audio::evt_id3data:        Serial.printf("ID3 data: ... %s\n", m.msg); break; // id3-data or metadata
        case Audio::evt_lasthost:       Serial.printf("last URL: ... %s\n", m.msg); break;
        case Audio::evt_name:           Serial.printf("station name: %s\n", m.msg); break; // station name or icy-name
        case Audio::evt_streamtitle:    Serial.printf("stream title: %s\n", m.msg); break;
        case Audio::evt_icylogo:        Serial.printf("icy logo: ... %s\n", m.msg); break;
        case Audio::evt_icydescription: Serial.printf("icy descr: .. %s\n", m.msg); break;
        case Audio::evt_image: for(int i = 0; i < m.vec.size(); i += 2){
                                        Serial.printf("cover image:  segment %02i, pos %07lu, len %05lu\n", i / 2, m.vec[i], m.vec[i + 1]);} break; // APIC
        case Audio::evt_lyrics:         Serial.printf("sync lyrics:  %s\n", m.msg); break;
        case Audio::evt_log   :         Serial.printf("audio_logs:   %s\n", m.msg); break;
        default:                        Serial.printf("message:..... %s\n", m.msg); break;
    }
}
````
**The detailed output could look like this:**

````
info: ....... Reading file: "/1.opus"
audio_logs:   Audio.cpp:6153 rangeStart: 6153, audioFileSize: 2365542, len: 2431078, 65535
info: ....... OPUSDecoder has been initialized
info: ....... stream ready
info: ....... syncword found at pos 0
ID3 data: ... Title: Non, je ne regrette rien
ID3 data: ... Album: Édith Piaf
ID3 data: ... Album: Platinum Collection
ID3 data: ... Date: 2007-08-17
ID3 data: ... Artist: Édith Piaf
ID3 data: ... Track number/Position in set: 7
ID3 data: ... Genre: French
ID3 data: ... Comments: Romantic (Songs-DB_Occasion_album)
ID3 data: ... Comments: Female Vocalist (Songs-DB_Custom2_album)
ID3 data: ... Comments: Paris (Songs-DB_Custom3_album)
stream title: Non, je ne regrette rien - Édith Piaf - Piaf, Édith - Édith Piaf
cover image:  segment 00, pos 0005232, len 03061
cover image:  segment 01, pos 0008336, len 04080
cover image:  segment 02, pos 0012459, len 04080
cover image:  segment 03, pos 0016582, len 04080
cover image:  segment 04, pos 0020705, len 04080
cover image:  segment 05, pos 0024828, len 04080
cover image:  segment 06, pos 0028951, len 02403
info: ....... Opus Mode: SILK_ONLY
info: ....... AudioDataStart: 33031
bitrate: .... 136059
info: ....... Duration (s): 141
info: ....... Bitrate (b/s): 136059
info: ....... Channels: 2
info: ....... SampleRate (Hz): 48000
info: ....... BitsPerSample: 16
info: ....... Opus Mode: CELT_ONLY
info: ....... Closing audio file "1.opus"
info: ....... OPUSDecoder has been destroyed
end of file:  1.opus
````
_ID3 data:_ are comments that are read from the metadata of the file or stream. Artist and Title are commonly used.
_cover image:_ are embedded images. These images can be present in one piece or in fragments. Fragments occur when the images are larger than an OGG block. An audio file can contain several images.
_evt_ lyrics:_ The metadata can contain “synchronized lyrics”, e.g. for karaoke. This event will be triggered at the times specified in the lyrics.

The events are "function calls" and may not directly call methods of the audio object.

````c++
bool eof = false;
void my_audio_info(Audio::msg_t m) {
    switch(m.e){
        case Audio::evt_eof:            Serial.printf("end of file:  %s\n", m.msg);
                                        eof = true;
                                        break;
    }
}

void loop() {
    audio.loop();
    vTaskDelay(1);
    if(eof){
        eof = false
        // do someting e.g. audio.connecttoFS(SD_MMC, "next_file.mp3");
    }
}
````

___
**audio_process_i2s**
````c++
void audio_process_i2s(int32_t* outBuff, int16_t validSamples, bool* continueI2S){
    outBuff[0] // sample 0 left
    outBuff[1] // sample 0 right
    outBuff[2] // sample 1 left
    outBuff[3] // sample 1 right
    outBuff[4] // sample 2 left
    outBuff[5] // sample 2 right
    ...
}
````
Here, the samples can be further processed before they are transferred to the I2S DMA.
This can be used for a BT transmitter, for example.

````c++
void audio_process_i2s(int32_t* outBuff, int16_t validSamples, bool* continueI2S) {
    int16_t* buff16 = reinterpret_cast<int16_t*>(outBuff);
    buff16[0] // sample 0 left LSB
    buff16[1] // sample 0 left MSB
    buff16[2] // sample 0 right LSB
    buff16[3] // sample 0 right MSB
    buff16[4] // sample 1 left LSB
    buff16[5] // sample 1 left MSB
    ...
}
````
___
**audio_process_raw_samples**
````c++
void audio_process_raw_samples(int32_t* outBuff, int16_t validSamples) {
    ....
}
````
same as `audio_process_i2s()`
only before volume and equalizer
suitable for a recorder function
___
**vu meter**
````c++
audio.settings.VU_LEVEL = true;
std::vector<uint32_t> vu; // l, r, peak_l, peak_r

void my_audio_info(Audio::msg_t m) {
    switch (m.e) {
        case Audio::evt_vu:
            vu = m.vec1;
            break;
	}
}
````
<img width="117" height="31" alt="image" src="https://github.com/user-attachments/assets/0b347f56-939e-43de-aa92-8bb0b69d625e" />

Callback cycle: (i2s_dma_desc_num * i2s_dma_frame_num) / (2 *sample_rate) <br>
e.g.  `(16 * 256) / (2 * 44100Hz) ~ 46.4ms`  <br>
Range of values: [left, right, peak_left, peak_right] uint8_t 

___
**spectrum**
````c++
audio.settings.SPECTRUM = true;
std::vector<uint32_t> sp, peak_sp;

void my_audio_info(Audio::msg_t m) {
    switch (m.e) {
        case Audio::evt_spectrum:
            sp = m.vec1;
			peak_sp = m.vec2;
            break;
	}
}
````
<img width="125" height="117" alt="image" src="https://github.com/user-attachments/assets/61b22c69-c7ca-4148-af95-491e10caae4f" />

Callback cycle: (i2s_dma_desc_num * i2s_dma_frame_num) / (2 *sample_rate) <br>
e.g.  `(16 * 256) / (2 * 44100Hz) ~ 46.4ms`  <br>
Range of values: [15 bands, 15 peak bands] uint8_t

___
## properties
These values are preset:
````c++
        uint16_t     DMA_DESC_NUM = 16;                // i2s - dma;  number of I2S DMA buffer
        uint16_t     DMA_FRAME_NUM = 256;              // i2s - dma;  number of frames in one DMA buffer
        uint16_t     FREQ_LS_HZ = 500;                 // IIR Filter: lowshelf
        uint16_t     FREQ_PEAK_HZ = 1800;              // IIR Filter: peakingEQ
        uint16_t     FREQ_HS_HZ = 6000;                // IIR Filter: highshelf
        float        QUALITY_SLOPE = 0.707;            // IIR Filter: quality (all shelfes)
        bool         IIR_FILTER = true;                // IIR Filter: true -> IIR filter (highshelf, bandpass, lowshelf) are enabled
        uint8_t      VU_BARS_ATTACK_STEP = 200;        // vu-meter:   bars rising steps
        uint8_t      VU_BARS_RELEASE_STEP = 30;        // vu-meter:   bars falling steps
        uint8_t      VU_BARS_HOLD_CYCLES = 1;          // vu-meter:   bars hold_cycles
        uint8_t      VU_PEAK_ATTACK_STEP = 200;        // vu-meter:   peak rising steps
        uint8_t      VU_PEAK_RELEASE_STEP = 10;        // vu-meter:   peak falling steps
        uint8_t      VU_PEAK_HOLD_CYCLES = 2;          // vu-meter:   peak hold_cycles
        bool         VU_LEVEL = false;                 // vu-meter:   true -> vu meter is enabled
        uint8_t      SP_BARS_ATTACK_STEP = 100;        // spectrum:   bars rising steps
        uint8_t      SP_BARS_RELEASE_STEP = 20;        // spectrum:   bars falling steps
        uint8_t      SP_BARS_HOLD_CYCLES = 1;          // spectrum:   bars hold_cycles
        uint8_t      SP_PEAK_ATTACK_STEP = 200;        // spectrum:   peak rising steps
        uint8_t      SP_PEAK_RELEASE_STEP = 10;        // spectrum:   peak falling steps
        uint8_t      SP_PEAK_HOLD_CYCLES = 2;          // spectrum:   peak hold_cycles
        bool         SPECTRUM = false;                 // true: spectrum analyzer is enabled
        bool         VOLUME_CONTROL = true;            // true: volume and balance control is enabled
        bool         ANTI_AUTOMUTE = false;            // deactivate DAC Zero-Data-Detect-Mechanism, e.g. PCM510xA (after 1025 LRCKs with zero I2S)
        float        VOL_FADING_SPEED = 50.0;          // mute, volume fading 1.0f (fast) ... 100.0f (slow)
        uint32_t     BUFFER_TRESHOLD_HLS = UINT16_MAX; // Level at which the HLS-TS stream starts and is reloaded
        bool         BT_SOURCE = false;                // activate Bluetooth source (only ESP32_S31)
````
They can be changed before `setPinout()`, for example:
````c++
Audio audio;
setup(){
    ...
    audio.settings.DMA_DESC_NUM = 16;
    audio.setPinout(I2S_BCLK, I2S_LRC, I2S_DOUT, I2S_MCLK);
    ...
}
````
___
**ANTI_AUTOMUTE**
DACs of the PCM510xA family mute their analog output when they receive digital silence. According to the datasheet (TI SLAS859C, section 9.3.2.3), the device “counts zero data over 1024 LRCKs (21 ms @ 48 kHz) before setting analog mute”, and by default both channels must be zero. When non-zero data returns, the output is un-muted, which can cause an audible click or pop.

This is easy to hit with gapless material, for example a whole album stored as a single file. The silent parts between songs are exact zeros, so the DAC mutes during the gap and un-mutes when the next song starts. The library delivers a continuous, correctly timed stream, but the click is still audible.
___
**BT_SOURCE**
With the ESP32-S31, it is possible to use BT-Classic, where BT_DEV_NANE is the name of the BT device.
````
audio.settings.BT_DEV_NANE = "Manhattan"
audio.settings.BT_SOURCE = true;
````

___






