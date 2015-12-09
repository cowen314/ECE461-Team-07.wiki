An idea for detection:

Most drones (that I've seen) do two things to a spectrum:  
(1) they add some sharp low frequency peaks  
(2) they add high frequency "garbage" that usually isn't well defined  

Given this, it might be good to break detection into a few processes:  
(calibrate) collect audio data from the environment, when no drones are transmitting. use the data collected to generate a baseline spectrum.  
(lo_detect) look for low frequency spikes  
(hi_monitor) look for changes in the high frequency components relative to the baseline spectrum
