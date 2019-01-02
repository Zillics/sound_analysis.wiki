# Instrument sound modeling and resynthesis
## Goal
The goal is to find a new way to model single notes of an instrument.
## Methods
### Splitting soundwave into Attack, Sustain and Release
To make it simple, we make the assumption that a note consists of three or two parts depending on the type of note: Attack and/or Sustain and Release. This is like the conventional definition of ADSR envelope (https://en.wikipedia.org/wiki/Envelope_(music)), but where A and D are merged into A.
A guitar string plucked for example consists of only Attack and Release, while a trumpet note consists of Attack, Sustain and Release.
The reason for splitting up the note this way is that these three regions have different characteristics, so it makes sense to model them separately. It is also convenient for creating the synth later on, because each of these parts react differently to how the synth is interacted with (the attack "amplitude" might depend on the velocity of the note while the length of the sustain region might depend of the time the note is on).
In order to do this splitting efficiently the first step is to create a function for automatically recognizing the regions for these 3 parts given the soundwave of one note.
This was implemented in the function get_adsr. The function was tested on a number of single note samples from a range of different instruments. On these test samples it performed well enough as a prototype.
Here are some examples of using the function (utilizing its plotting function):
![Banjo](https://github.com/Zillics/sound_analysis/blob/master/Documentation/ADSR/adsr_banjo.png)
![Trumpet](https://github.com/Zillics/sound_analysis/blob/master/Documentation/ADSR/adsr_trumpet.png)
![Violin](https://github.com/Zillics/sound_analysis/blob/master/Documentation/ADSR/adsr_violin.png)
The algorithm is quite simplistic, but it seems robust enough for different instrument types for my prototype application. It analyses the gradient mean amplitude for all harmonic frequencies from the spectrogram and makes decisions of where the start points for sustain and release are based on the maximum and minimum points of this curve as well as rolling variance. For a full understanding of how it works, feel free to look into the get_adsr function.
### Splitting the soundwave into its harmonic frequencies

### Modeling the sustain part
The goal is to find a way to automatically create a time-series model for the harmonic frequencies. Once this is done, some noise elements could be added in order to make the resulting sound more realistic.
The approach used will be to create a simple model for each harmonic frequency. More specifically, how the amplitude of each harmonic oscillation changes over time. It is important that the models used are divided into a trend element (how the mean of the amplitude changes over time), because this variable will have to be dependent on the velocity of the note or other control inputs of the synth. Time series modeling was a new concept for me so I had to read into it. A few different approaches were tried:
## ARIMA
This seems to be a popular method to model periodic time-series data. It takes the trend element into account so it should work for our application. With the statsmodels library it was relatively easy to fit a model on the harmonic frequencies. The first challenge was to find out whether the ARIMA hyperparameters p,q,d could be either automatically tuned for each wave or a specific configuration could work globally for all frequencies. The former option I did not find any solution for, so I opted for the latter. After some experimentation and looking at graphs the configuration 5,2,0 was found to work well enough. A small fraction of the frequencies could not be modeled with these parameters. Because the goal is to transfer these parameters to the C++ synth, I had to figure out a way to manually make predictions based on the fitted ARIMA model parameters, without using the standard prediction functions of the statsmodels library. This turned out to be harder than I thought. By looking at ARIMA mathematical equations and the source code of the statsmodels prediction functions I found a way that came close, but did not make exactly the same predictions as the standard prediction functions. Below is a comparison on a few frequencies (on a real violin note). I also tried to generate samples with the ARIMA model for each frequency by generating random noise with similar mean and standard deviation as the amplitude for given frequency. This was a quick-and-dirty approach for ensuring that the generated samples stay within reasonable borders at all times.

![ARIMA predictions for a random harmonic frequency](https://github.com/Zillics/sound_analysis/blob/master/Documentation/ARIMA/ARIMA_1/ARIMA_1.png)

![ARIMA predictions for a random harmonic frequency](https://github.com/Zillics/sound_analysis/blob/master/Documentation/ARIMA/ARIMA_1/ARIMA_2.png)

![ARIMA predictions for a random harmonic frequency](https://github.com/Zillics/sound_analysis/blob/master/Documentation/ARIMA/ARIMA_1/ARIMA_3.png)

After looking into what the ARIMA model actually does, I realized that it is simply repeating the previous samples. This makes it completely useless, and using it for generation is just as good as using the numpy random generation directly. The cause for the problem could be the tiny amount of samples used combined with an unsuitable model causing overfitting. The next step will be to try the Prophet library.

The code: 

`	freqs,amps,freq_idx = get_harmonics(S,freqs,plot=False)
	plt.ion()
	for i in range(freq_idx.shape[0]):
		if(True):
	        fig, ax_list_ = plt.subplots(3,1)
		fig.set_size_inches(30,20)
		S_freq = S[freq_idx[i],:]
		model_result,mu,arparams,_ = fit_ARIMA(S_freq)
		model_result.plot_predict(ax=ax_list_[0])
		ax_list_[0].set_title('ARIMA predictions using statsmodels plot_predict')
		predictions = predict_ARIMA(S_freq,mu,arparams,d=2)
		ax_list_[1].plot(S_freq,color='orange',label='Real value')
		ax_list_[1].plot(np.array(range(9,S_freq.shape[0])),predictions,'b',label='Custom function for ARIMA predictions')
		ax_list_[1].set_title('ARIMA predictions using custom ARIMA prediction function')
		ax_list_[1].legend()
		noise = np.random.rand(S_freq.shape[0])*np.std(S_freq) + S_freq.mean()
		predictions_2 = predict_ARIMA(noise,mu,arparams,d=2)
		#model_result.plot_predict(ax)
		ax_list_[2].plot(np.array(range(9,S_freq.shape[0])),predictions_2,label='Randomly generated samples')
		ax_list_[2].plot(S_freq,label='Real value')
		ax_list_[2].set_title('Randomly generated values through ARIMA model')
		plt.legend()
		plt.draw()
		plt.pause(0.001)
		time.sleep(5)
		plt.close('all')
`

## Prophet library
TODO