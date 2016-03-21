## How To: Add An Audio-Processor
Any component which deals with audio-data in some way (e.g. converting them, amplifying the volume, storing them in a file) is added as an audio-processor.
To add a new *AudioProcessor*, following steps are required:
- Create a class publicly extending **AudioProcessor**
- Implement the functionality into this class
  - Use *configure()* to initialize the component and set all user-defined and settings-dependent values
  - Use *processInputData()* to process audio-input (coming from the microphone, being sent to the remote device)
  - Use *porcessOutputData*() to process audio-output (received from the remote device, being played out)
  - Don't forget to *cleanUp()* all the allocated resources!
- Add the newly created *AudioProcessor* to **AudioProcessorFactory**
  - This is required if the user (or any other component) should be able to add the processor on demand
  - Create a new unique name and add it to the list for *getAudioProcessorNames()*
  - Add the constructor-call to *getAudioProcessor()* which will create a new processor-instance
  - Make sure to surround all accesses to your processor with HEADER_GUARDS or make sure, the processor is available in any distribution to prevent compilation errors on different systems
- Your done!

Additional options:
- If the processor required additional configuration, register new **Parameters** (or re-use appropriate existing) and get their values in *configure()* (See *GainControl* as example)
- For codecs which should be able to be used with **SIP**, add the supported audio-formats to **SupportedFormats**, they are automatically mapped to the correct audio-processor, if their names match
- If the processor uses some external library, add it to the CMakeFiles. It is recommended to make all external libraries (and therefore their wrappers) optional, if possible