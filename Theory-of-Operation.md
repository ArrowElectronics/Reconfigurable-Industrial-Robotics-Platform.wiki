## Motor Control Demo 

The Motor Control Demo utilizes 4 different _Demo Modes_ that illustrate the importance of _SINC_ filter and control algorithm synchronization. The _Demo Modes_ configure the system to showcases both optimal as well as non-optimal current measurement and its relation to execution of the motor control algorithm. The user can interact with the servo drive and monitor the performance of current feedback in real time. The following sections describe the details of the demo and the various demo modes. Following that, the GUI is introduced and a step by step guide to running the demo is presented.  
  
When it comes to feedback for the motor control algorithm, the most critical part is phase-current measurement. _Figure 1_ shows the servo drive system consisting of a 3-phase AC motor which is driven by a switching inverter. Two resistive shunts in series with the phases together with two isolated sigma-delta ADCs are used to measure the phase currents and provide feedback for the motor control algorithm. The quality of the feedback is directly related to both dynamic and steady-state performance of the system. As control performance increases, the system becomes more and more sensitive to non-ideal effects such as timing accuracy, offset/gain errors and synchronization of multiple feedback channels. While the performance of the ADC is important, there is a high risk of introducing non-ideal effects in the rest of the feedback path as well.  
  
<br>  

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig1_motor_control_system.png" width="600" hspace="100" />  
  
<br><br>  
  
  

The typical signal chain, when using a sigma-delta ADC, is shown in Figure 2. An analog input voltage is created by letting the phase current pass through a resistive shunt. The sigma-delta ADC converts the analog signal into 1-bit data stream and provides galvanic isolation so everything that follows the ADC is isolated from the motor phase potential. Following the converter is demodulation in the form of a filter. The filter converts the 1-bit signal into a multi-bit signal (M—bit) and brings the data update rate down through the process of decimation. While the decimation in the filter lowers the data rate, typically it is still too high to match the update rate of the control algorithm. To solve this a final down-sampling stage is added.   

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig2_sigma_delta_chain.png" width="800" hspace="80" />  
    
<br>  
    

## SINC Filter Synchronization 

_Sigma-delta ADCs_ and _SINC filters_ are often criticized for being difficult to control in the time domain and for their lack of a defined sampling instant. When compared to a conventional ADC, with a dedicated sample-hold circuit, there is some reason for these concerns. However, there are ways to work around this. As will be shown in this section, it is crucial to synchronize the _SINC filter_ to the rest of the system and to _sample_ the phase current at the right instant. If this is not done correctly the resulting measurement will suffer from significant distortion.  

The output from a SINC filter is not a representation of what the input to the sigma-delta ADC is at that instant. Rather, the output is a weighted average of what the input was during a windowed period in the past. This behavior is due to the filter’s impulse response. The left side of _Figure 3_ shows the impulse response of a _SINC3_ with a decimation rate of 5. The figure shows how the filter output is a weighted sum of the input sequence which gives most weight to samples at the center and less weight to samples at the beginning/end. 

Before proceeding, a few basic definitions are needed. The _sigma-delta ADC clock_, also called the _modulator clock_, is referred to as _fmod_. The decimation rate (DR) determines the decimation frequency (fdec) and is linked to fmod as shown in equation (1.1):  
  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/decimation_rate.png" width="450" hspace="200" /> 

	 

The right side of Figure 3 shows the effect the impulse response has on the filter’s step response. As the step is applied, the filter output is unaffected, and it takes 3 full decimation cycles before the filter reaches steady state. Based on this, some important properties of a SINC3 filter can be stated: 

* The group delay is 1.5 decimation cycles long 

* The settling time is 3 decimation cycles long 

These properties are very important when it comes to synchronizing the filter to the control system. 

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig3_SINC_filter_IR.png" width="800" hspace="80" />



Before discussing SINC filter synchronization, the characteristics of the input signal must be defined. This, in turn, will define what the filter must be synchronized to.  

_Figure 4_ shows a simulated phase current of a 3-phase permanent magnet motor driven by a voltage source inverter. The modulation scheme is Space Vector PWM, and the switching frequency is 10kHz. The motor is loaded to 5A peak phase current and the rotational speed is 3000rpm. With 3 pole-pairs this results in an electrical fundamental period of 6.67ms. 

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig4_motor_phase_current.png" width="500" hspace="100" />
  
<br><br>  

The phase current can be seen as two components: an _averagecomponent_ and a _switching component_. For control purposes, only the average component of the current is of interest, so the switching component must be fully removed. The most common way to extract the average component is to sample the signal synchronized to the PWM waveform applied to the motor terminals. This is illustrated in _Figure 5_. The top signal shows the switching waveform of a phase current, the middle signal shows a high-side PWM signal for the corresponding inverter phase-leg and the lower signal shows the synchronizing signal from the PWM timer. The PWM Synchronization signal is asserted at the beginning- and the center of a PWM-cycle. For simplicity, it is assumed that all three phases run with a duty-cycle of 50% which means there is only one rising slope and one falling slope of the current.  At the rising edge of PWM Synchronization signal the current assumes its average value so if the currents are sampled at exactly this instant, the switching component is fully suppressed.  Effectively, the sample-hold circuit is equivalent to a filter with infinite attenuation at the switching frequency. 

 

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig5_measuring_phase_current.png" width="700" hspace="60" />
  
<br><br> 

When this kind of sampling is applied to the waveform shown in Figure 4, the result is shown on the left of Figure 6. The right side shows a close-up of the actual phase current and the sampled current. Note how the sample-hold process completely removes the ripple.   

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig6_ideal_sampling_phase_current.png" width="800" hspace="80" />  
  
<br><br>  
  

A per-unit representation of the sampled current is used where `0A` is mapped to `0.5` and _full scale_ is `8A`. This scaling is chosen for easier comparison to the sigma-delta measurements that follow. The result shown in Figure 6 is the ideal scenario with only the fundamental component left after sampling. As such, these data can be considered the benchmark to which the sigma-delta measurements will be compared.  
  


### Sigma-delta measurement and aliasing 

With the ideal sample-hold ADC, it is possible to extract the fundamental component because of tight control of the sampling instant. However, sigma-delta conversion is a continuous sampling process and the ripple component will inevitably be part of the measurement.  

With sigma-delta conversation there is a close link between _decimation rate_ and _signal-to-noise ratio_ (_SNR_). The higher the decimation rate is, the more effective number of bits (_ENOB_) of the output. The downside is as decimation rate increases the group delay also increases so the designer has to compromise between signal resolution and delay in the feedback chain. As a general rule the delay must be kept small compared to the control cycle period. For motor control, typical decimation rates fall in the range of 128 to 256 which provides a good compromise between SNR and group delay.  

Suppose the phase current shown in Figure 4 is measured with a sigma-delta ADC clocked at 20MHz and the data stream is demodulated by a SINC3 using a decimation rate of 256. The result is shown in Figure 7 A.   

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig7_output_from_SINC.png" width="800" hspace="80" />  
  
<br><br>  

 

The fundamental component of the phase current is obvious, but the measured signal is very noisy when compared to the ideal sampling shown in Figure 6 A. So while the ADC and SINC filter by themselves provide impressive ENOB numbers, the quality of the feedback signal is quite poor. The reason for this can be seen in Figure 7 (B) which shows a close-up of the SINC filter output and the actual phase current. Notice how the _10kHz switching component_ of the phase current is phase shifted but hardly attenuated by the SINC filter. Now, suppose the motor control algorithm is executed once per PWM period and that the latest SINC filter output is read at the beginning of the period. Effectively the SINC filter output is down sampled to match the update rate of the control algorithm. The down sampling and resulting signal are shown as _Sampled SINC Output_ in Figure 7 (B). When a full fundamental period is filtered and sampled at the PWM rate, the result is shown in Figure 8 (A).  

 
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig8_sampled_output_from SINC.png" width="800" hspace="80" />  
  
<br><br>  
 
 
It is clear the phase current measurement is highly distorted and would lead to poor control performance. Increased torque ripple and a need to reduce bandwidth of the current control loop should be expected. If the measurement in Figure 8 A is subtracted from the ideal measurement (Figure 5 A) the error is obtained, see Figure 8 B. The error is approximately `7%` of the full scale signal which is very far from matching the expected `14 ENOB`.  

The example demonstrates a very common operating mode of sigma-delta based current measurement and it has led designers to conclude sigma-delta ADCs are unsuited for motor drives. However, the example does not demonstrate the poor performance of the ADC itself. Rather, it demonstrates poor performance of the remaining signal chain because it is not properly set up for phase current measurement.  

The ADC samples the input signal at several mega-hertz (typically 10-20MHz), and with a decimation rate of 256 the SINC filter effectively removes the modulation noise. With such a high sampling rate the ripple component of the phase current is present in the filter output and that that can become a problem in the down sampling stage of the signal chain, see Figure 2. If the ripple component is not sufficiently attenuated, and the motor control algorithm consumes current feedback at the PWM rate, the result is aliasing due to down-sampling as illustrated by the example above. 

To avoid aliasing the signal must be free of energy above half the down-sampling frequency, as per standard sampling theory. In the example the signal was down-sampled to 10kHz so any noise at 5kHz or higher will fold into the measurement. As shown, there was plenty of 10kHz switching noise left in the signal after the SINC filter. One option to attenuate the 10kHz noise is to increase the decimation rate but doing so would result in unacceptable long group delay. A different approach is needed. 

### Improving Measurement Through Synchronization 

The main problem with the approach discussed in the previous section is illustrated in _Figure 9_. The output from the SINC filter is read at some instant uncorrelated to the switching component of the phase current. When the output is read, the filter delivers a weighted average of the input signal according to the impulse response. Sometimes this weighted average spans the low point of the switching waveform and sometimes it spans the highpoint.  As a result, the signal used as feedback contains significant random noise with frequencies from 0Hz to half the PWM frequency. 
  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig9_impulse_response.png" width="700" hspace="80" />  
  
<br><br>  
 


A sigma-delta ADC samples continuously and the SINC filter outputs multiple measurements per PWM cycle (typically 10-20). Since each measurement spans 3 decimation cycles the impulses responses overlap. For simplification, only 3 of these measurement/impulses responses are shown Figure 9. 

The source of the problem is that the impulse response is not locked to the switching component of current which in turn is locked to PWM. The solution is to select the decimation rate so that there are a fixed integer number of decimation cycles per PWM period. For example, with a PWM frequency of 10kHz, a modulator clock of 20MHz and a decimation rate of 200, there is exactly 10 decimation cycles per PWM period. With a fixed number of decimation cycles per PWM period, the impulse response is always locked to PWM  and the measurement used for feedback is captured at the same point within the PWM cycle.  

However, not only does the impulse response need to be locked to PWM. It is also very important to correctly align the phase of the impulse response with respect to PWM. With the center of the impulse response located around the beginning or around the center of a PWM period, where the phase current is exactly at its average value, the harmonic error is eliminated. Around these points the switching waveform is symmetrical, so by having an equal number of measurement points on either side, the ripple component averages average out. 

_Figure 10_ shows the impulse response centered at the beginning of a switching period. Around this point the switching waveform is symmetrical so by having an equal number of measurement points on either side, the ripple component averages out to zero around this point. 

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig10_impulse_response.png" width="780" hspace="60" />  
  
<br>  
 

With the impulse response locked and centered around the instant of average current, the resulting measurement is shown in _Figure 11 A_ and the measurement error is shown in _Figure 11 B_. Similar to an ideally sampled measurement the signal is free of both white noise and gain error. 

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig11_sampled_output_From SINC.png" width="780" hspace="60" />  
  
<br>  

 

The presented results show the quality of a sigma-delta measurement relies on much more than just the decimation rate. The common belief that increasing the decimation rate will result in higher effective number of bits is only true in the absence of aliasing. Controlling the filter update rate and phase with respect to the input signal is much more important than the decimation rate. As an example, compare _Figure 8_, which was based on a decimation rate of `256`, and _Figure 11_, which was based on a decimation rate of `200`. Lowering the decimation rate improved the measurement significantly. 

## SINC Filters Optimized for Synchronization 

An alias-free sigma-delta measurement is possible by correct alignment of the SINC filter impulse response to PMW. While the method is straight forward it is difficult, and in many cases impossible, to find a system configuration that gives the desired result. To illustrate this, assume the SINC filter and the PWM block shares a common system clock source that runs at _fsys_. The modulator clock, `fmclk`, is then determined by equation (1.2). 

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fmclk.png" width="450" hspace="200" />  
  
	 

Where `Dmclk` is the clock divider for the modulator clock. Similarly, the PWM frequency, `fpwm`, is determined by equation (1.3).  
   
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fpwm.png" width="450" hspace="215" />  
  
	 
Where `Dpwm` is the clock divider determining the PWM frequency. Finally, the _decimation rate_ (data rate) from the SINC filter is given by equation (1.4).  
 
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fdec.png" width="450" hspace="210" />  
  
	 

Where `Ddec` is the clock divider for the decimated clock. By:  
  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fdec_divby_fwm.png" width="450" hspace="210" />  
  
	 

Where `N` is an integer. By combining , and :  
  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/Dpwm_divby_DmclkxDdec.png" width="450" hspace="210" />  

	 

Clearly, only a limited selection of clock scalers, `Dx`, satisfy . Furthermore, most often there are tight restrictions on how the clock scalers can be selected. For example, a system may be required to run at a certain PWM frequency (say 10kHz) or use a certain modulator clock (say 20MHz). Another complication is the limited number of options when it comes to selecting the modulator clock. For example, if `fsys` is `100MHz` the only reasonable choices for `Dmclk` falls in a limited range of integers `5` to `10` (20MHz down to 10MHz). 

Given all these restrictions it is very difficult, if not impossible, to find clock scales that give the desired alignment between impulse response and PWM. What typically happens is the user is forced to select clock scalers that satisfy the equation rather than selecting clock scales that results in desired PWM frequency, modulator clock and signal-to-noise ratio. Also, if one of the frequencies changes over time it becomes impossible to find a valid configuration. This is quite common in multi-axes systems where a single motion controller synchronizes multiple motor controllers in a network. 

While the alignment scheme gives excellent measurement performance it can prove to be impractical. In the following section a new type of SINC filter is presented. The filter offers optimum measurement performance and at the same time allows the user to select all clock dividers independently. 

### Flushing SINC Filter 

A traditional 3rd-order SINC filter is shown in _Figure 12_. The filter generates the modulator clock to the ADC by scaling the system clock, and in return the ADC generates a 1-bit data stream to the filter.  The filter function itself consist of 3 cascaded integrators, `1/(1-z-1)`, clocked at the same rate as the modulator, and 3 cascaded differentiators, `1-z-1`, clocked at the decimated clock. 

 
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig12_traditional_3rd_order_SINC.png" width="650" hspace="60" />  
  
<br><br>  
 
The SINC filter and ADC are operated by continuously applying a clock to both. As a result, the filter outputs data continuously at a fixed rate determined by the decimated clock. The data rate from the filter is typically higher than the update rate of the motor control algorithm, so a number of the filter outputs are rejected. Only when the impulse response is centered around the ideal measurement is the output captured and used as feedback. 

With space-vector modulation the phase current only assumes its average value two times per PWM period. Following this, there are only two possible alias-free SINC data output per PWM cycle, so there really is no need to let the filter run continuously. It is actually sufficient to only enable the measurement when the feedback is needed and then disable at all other times. In other words, the measurement operates in an _on/off_ mode not unlike a conventional ADC.  

A problem with the _on/off_ mode of operation is the modulator clock and filter clock are derived from the same system clock. That means both the filter and the ADC operate in an _on/off_ mode, which is not recommended because it will result in reduced performance. The reason is the modulator in the ADC is a higher order system with a certain settling time and damping. So when first applying a clock to the ADC, the modulator needs to settle before the output bit-stream can be trusted. To solve these problems a new filter structure is proposed, see _Figure 13_. 

 
 
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig13_SINC_filter.png" width="700" hspace="60" />  
  
<br><br>  
  
As the standard SINC filter, the core consists of 3 cascaded integrators and 3 cascaded differentiators. However, the filter has several features that allow for new operating modes. Firstly, the filter has a new _Clock Generator_ function that separates the modulator clock from the integrator clock. That makes it possible to continuously clock the ADC but only enable the integrator clock when obtaining a measurement. Secondly, the filter has a new _Filter Control_ function. With reference to a _Synchronization Pulse_ the control block handles all timing and trigging needed to operate the filter. The primary function of the filter controller is flushing the filter which involves initializing all filter states and timers, filter ahead of starting a new measurement, as well as enable/disable the integrator clock at the right instances. Finally, the filter has a new _Buffer and Interrupt Control unit_ which sorts through the output data and captures the correct measurement. The _Buffer and Interrupt unit_ also notifies the motor control application by interrupt when a new measurement is ready to be consumed. The timing diagram in Figure 14 shows how the filter operates.  
  

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig14_timing_diagram_of_SINC.png" width="750" hspace="60" />  
  
<br><br>  
  
To start a measurement, a _Synchronization Pulse_ (Sync Pulse) is applied to the _Filter Controller_. Typically, this pulse indicates the start of a new PWM cycle. The _Sync Pulse_ starts a timer which is configured to expire exactly 1.5 _Decimation cycles_ before the desired measurement point. At this point, the _Integrator Clock_ and _Decimated Clock_ are enabled and the filtering process begins. After 3 _Decimation Cycles_ (settling time of a 3rd order SINC filter) the _Buffer and Interrupt Controller_ captures the Data Output and asserts the Interrupt. In the figure, notice how the measurement is centered around the _Synchronization Pulse_. The sequence repeats itself at the next Synchronization Pulse.  

The proposed SINC filter solves the problem of synchronization of a conventional SINC filter. The filter and its operating mode do not make any assumptions about PWM frequency, modulator clock or decimation rate. It works equally well with all system configuration and even if the PWM frequency varies over time. Since the filter is effectively reset for every measurement it is also insensitive to drift between the clocks.  
  


### Demo Modes 

The demo system contains 4 preconfigured operating modes (_Mode 1_ - _Mode 4_) which the user can preselect from the GUI. The demo modes highlight the phase current measurement techniques discussed above and lets the user monitor the results in real time through plotting window in the GUI.  

While the control system supports closed-loop field-oriented control, some _Modes_ configure the system to run in open-loop control (no speed- or current control). A closed current loop is sensitive to measurement noise and the noise will couple through the current loop. By operating in open loop, any effects from the current controllers are eliminated which makes it possible to compare results directly.  

For phase current measurement the system has 2 isolated sigma-delta ADC (ADuM7701) followed by two 3rd order SINC filters. The SINC filters are implemented using the design recommendation discussed above including the flushing SINC mode of operation. For comparison, the _Modes_ illustrate both the traditional continuously operating filter as well as the flushing filter. 

Except for alignment to PWM, the _Modes_ configure the system with identical parameters, including decimation rate which is set to `125` in all modes. Any difference in the measurement results can therefore be contributed to the effect of aligning the SINC3 impulse response correctly to PWM or not. The control algorithm is executed at `10kHz` and the modulator clock is `12.5MHz`. 

The details and expected results of each _Mode_ are listed below. 

#### Mode 1: Closed loop FOC with optimum settings of flushing SINC filter  
 

In _Mode 1_ the system operates with full closed-loop field-oriented control. _Mode 1_ is the only close-loop mode and as such not comparable to _Mode 2_, _Mode 3_ and _Mode 4_. It is, however, the mode that offers best control performance and demonstrates the capability of the system. A block diagram of the closed loop control algorithm is shown in Figure 15. 

 
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig15_FOC_ctrl_loop.png" width="750" hspace="70" />  
  
<br><br> 

The voltage fed Inverter drives a three-phase ac motor under the control of a PWM modulator. Utilizing _Space Vector Modulation_ (SVPWM), the inverter produces fixed frequency variable duty cycle waveforms, `vu`, `vv` and `vw`, modulated with the target motor voltage and frequency. The motor windings filter the high frequency components, and motor current is at the modulation fundamental frequency with some residual ripple.  

As feedback for the control algorithm, the motor currents `iv` and `iw` are measured with sigma-delta ADC and the rotor position `qr` is measured with an incremental encoder. The 3 phase currents are projected on to a 2-phase reference frame using the _Clarke transform_, which produces `ia` and `ib`. Finally, _Reverse Park transform_ is used to project the phase currents onto a rotating reference frame locked to the rotor position. Hereby the feedback for the current controller, `id` and `iq`, are obtained. `id` is aligned with the flux of the permanent magnet on the rotor of the motor and `iq` is the torque producing component of the current. 

The system has 3 control loops: An outer _Velocity Loop_ and two inner _Current Loops_. The _Velocity Loop_ controls the motor speed `wr` by generating a torque command `Iq*` for the current loop. The _Current Loops_ control the d- and q components of the phase currents by generating voltage references, `vd*` and `vq*` for the motor. In this system, the reference for the d-axes current controller, `Id*`, is always set `0`, meaning no field-weakening. 

The reference voltages, `vd*` and `vq*`, are aligned to the rotor position using _Forward Park transformation_ which produces `va` and `vb`. These 2-phase AC quantities are transformed into 3 phase quantities using _Forward Clark Transform_ which produces reference voltages, `vu`, `vv` and `vw`, for the _Power Inverter_. 

The PWM modulator provides synchronizing triggers for the whole system, including SINC filter, Encoder interface, and execution of the control algorithm. The update rate of the control system is 10kHz. However, the speed loop is down sampled to an update rate of 10kHz. 

The current loops are tuned to a bandwidth of 1kHz. Figure 16 shows measured step responses of both the `iq` loop (left) and `id` loop (right). 

 
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig16_current_loop_step_resp.png" width="750" hspace="70" />  
  
<br><br>  
 
Control performance of the speed loop is shown in _Figure 17_. Note how the speed reference is rate limited to avoid unrealistic acceleration rates. 
  
  

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig17_speed_loop_step_response.png" width="400" hspace="220" />  
  
<br>  
  
  

In _Mode 1_, the system operates with optimum settings and a flushing SINC3 filter correctly aligned to PWM. A timing diagram of the SINC filter operating mode is shown in _Figure 18_. 

 
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig18_SINC_filter_operation.png" width="700" hspace="80" />  
  
<br>  
  
  
 
#### Mode 2: Open loop control with optimum settings of flushing SINC filter   


In _Mode 2_ the SINC filter and current feedback operates with optimum settings and a flushing SINC3 filter exactly like _Mode 1_, see _Figure 18_. However, in _Mode 2_ the control algorithm is open loop, meaning the control algorithm does not utilize any feedback (phase current and rotor angle).  The algorithm simply applies 3 AC voltages to the motor with a frequency determined by the speed reference and an amplitude proportional to the speed reference. 

Control performance in open loop is quite poor and especially at low speed the motor is not likely to follow the speed reference. In open loop it is recommended to run the motor at ~250rpm which gives stable operation and reasonable current amplitudes. In open loop the speed reference is limited to 500rpm. 

By operating in open loop, any effects from the current controllers are eliminated which makes it possible to compare results from the different operating Modes directly. 

_Figure 19_ shows the expected results when operating in _Mode 2_. The left side of Figure 19, shows the phase current measurements when the motor is stopped but the power inverter is switching with a duty-cycle of 50% on all phases (0 rpm). In this operating mode the measurement shows the noise level of the measurement. The right side of Figure 19, shows the phase currents when the motor is running open-loop at `250RPM`.  

The filter is configured to only run for 3 decimation cycles around the ideal measurement point but otherwise disabled. The result is optimal performance of the current feedback system.  

  

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig19_mode2.png" width="700" hspace="80" />  
  
<br><br>  
  
#### Mode 3: Open loop control with optimum settings of continuously operating SINC filter   


In _Mode 3_ the motor control algorithm runs open loop and the SINC filter runs continuously. The SINC filter impulse response is locked and correctly aligned to PWM. With the center of the impulse response located around the beginning of a PWM period, where the phase current is exactly at its average value, the harmonic error is eliminated.  

A timing diagram of _Mode 3_ is shown in _Figure 20_. In this example there is an integer number of decimation cycles per PWM period (4) and the impulse response is aligned with the ideal measurement point. Note that once the filter has been started, it runs continuously. 

 
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig20_SINC_filter_mode3.png" width="700" hspace="80" />  
  
<br><br>  


_Figure 21_ shows measurement results when operating in _Mode 3_. The results in _Figure 21_ are directly comparable with the results in _Figure 19_. As expected, the measurement performance is identical. 

 

 <img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig21_mode3_cont_op.png" width="700" hspace="80" />  
  
<br><br> 

 

#### Mode 4: Open loop control with non-optimum settings of continuously operating SINC filter   

In _Mode 4_ the motor control algorithm is open loop and the SINC filter runs continuously. In contrast to _Mode 3_, where the SINC filter impulse response was correctly aligned to PWM, the SINC filter is unaligned to PMW in _Mode 4_. There is a non-integer number of decimation cycles per PWM cycle and the phase between SINC filter impulse response and PWM drift over time.  

A timing diagram of _Mode 4_ is shown in _Figure 22_. In this example there is 4 decimation cycles per PWM period. Note that once the filter has been started, it runs continuously. 

 
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig22_SINC_filter_mode4.png" width="700" hspace="80" />  
  
<br><br> 
 

_Figure 23_ shows measurement results when the SINC filter impulse response if unaligned to PWM (Mode 4). When comparing the results in Figure 23 to the results in Figure 19 and Figure 21, it becomes clear how important proper configuration and operation of the SINC filter is. 

 
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig23_cont_oper_mode.png" width="700" hspace="80" />  
  

## Running the Demo  

This section details the basic use of the Python Motor Control GUI application. It describes the steps taken to connect to a board over the serial port, starting the motor, and the options available to the user.  

### Launching The GUI  

There are two options available to the user to run this application. There is the basic python script, which requires additional setup, described in the _Python Setup_ section. The simpler option is to run the executable (.exe), which has been designed to run on a Windows machine.   

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig24_mot_ctrl_app.png" width="600" hspace="80" />  
  
### Connecting to the Board   

Once the application launches, the first step is to connect to the board. In the connect frame, there is a dropdown, which contains a list of all available _Serial Ports_ on the computer, and a connect button. Select the port of the board (which can be found on a Windows machine in _Device Manager_) and click __connect__. If a connection is correctly established, the connect button turns green and now displays the text `Disconnect`. You can disconnect from the board either by clicking this button or simply by closing the window.  
  

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig25_connection_ser_port.png" width="700" hspace="80" />  
  
<br>  
  
### Running the Motor  

Once connected, the motor can be controlled via the _Motor Control_ frame. Click __Start__ to begin motor operation with the default configuration (_Mode 1_). The motor speed is set to `0 RPM` each time it is started. To change the speed, simply move the slider, or enter a specific value in the motor text field. If the motor does not rotate, ensure that you have correctly connected, and that the motor and carrier board are being powered correctly.
When you have finished using the motor, ensure that the motor is stopped before closing the program.   
  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig26_starting_the_motor.png" width="700" hspace="80" />  
  
<br>  
  
### Setting Motor Options  
  

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig27_motor_options_frame.png" width="350" hspace="210" />  
  
<br>  
 
 

#### Modes  

A number of modes of motor operation are available within this application. These are predefined configuration which are sent to the motor to demonstrate the effect of a correctly tuned SINC filter. The description of these modes is as follows:  

* 	Mode 1: Closed loop FOC with optimum settings of flushing SINC filter
*	Mode 2: Open loop control with optimum settings of flushing SINC filter
*	Mode 3: Open loop control with optimum settings of continuously operating SINC filter
*	Mode 4: Open loop control with non-optimum settings of continuously operating SINC filter  

These descriptions are also available within the application by simply moving the cursor over each of the mode buttons for a short time.  

#### Plotting  

The __Enable Plot__ option interacts with the plot to toggle the plotting of SINC filter current data. Selecting this option sends a message to the motor to continuously send frames of SINC filter data to the application, which by default is plotted in scaled float format. As this option starts communication to the motor, commands to start, stop and change motor speed are disabled while this option is selected.  

The __Raw ADC Data__ option may be selected before enabling the plot to change the format of the incoming data from scaled floating point data to raw data (unsigned integer) coming directly from the SINC filter.  
  
__Log Data__ can be enabled while data is being plotted and continuously logs the last frame of data from the motor, whether this data is raw or float. Data are stored in the text file `logfile.txt`.  

__FFT__ is an option which plots the _Fast Fourier Transform_ of the motor current data. This replaces the _Current-against-time_ data and instead plots _Current-against-frequency_.  
 
The _Hold Frame_ option is used alongside the FFT plot, by saving a freeze-frame of the current FFT data. This allows the user to compare data from one mode to another. As the motor cannot update it’s mode while it is running the process for displaying one mode against another is as follows:  

*	Select initial desired mode (e.g. _Mode 2_)
*	Start the motor 
*	Set the motor’s speed to some value (e.g. 250 RPM)
*	Enable the motor plot
*	Press the __Hold Frame__ button to freeze-frame the current data.
*	Stop the motor plot, and then stop the motor
*	Select a new mode (e.g. _Mode 4_)
*	Start the motor and set its speed to the same value (e.g. 250 RPM)
*	Select __Enable Plot__
*	The new mode is displayed and can be compared to the freeze-frame of the previous mode
*	The __Hold Frame__ command can be used to compare any number of modes
*	Use the __Clear Frame__ command to clear all frozen frames of data

An example of the FFT with _Hold Frame_ is shown in _Figure 28_. This plot was obtained by first running the motor in Mode 2 at 250 RPM (Frame 1 Mode 2: U, V) and second by running the motor in _Mode 4_ at 250 RPM (Phase U, Phase V). Notice how _Mode 4_ shows significant more noise ~3200Hz due to incorrect alignment of the SINC filter impulse response.  

 <img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig28_comparing_fft.png" width="800" hspace="80" />  
  
<br>   


#### Down Sample  

The _Down Sample_ option consists of an entry box and a submission button. The entry box takes an integer argument and updates the motor down sampling factor by this amount. This increases the sampling time for individual data points. Essentially, this multiplies the base timescale of the data (0.02 seconds) by the down sampling factor, to show data over a longer period of time. The number of data samples remains the same (200).  
 
### Python Setup  

An alternative to running the GUI as an executable is to run it as a Python script. To do so the user need to install required tools and set up the environment. Note, this is optional and only required to run the GUI as a Python script.  

The service used for package management and code distribution in this project is Anaconda. This allows for the user to recreate the python environment used for this project with ease. The environment created for this project can be imported using Anaconda and a _.yml_ file. If you wish to create an environment from scratch to run the project yourself, simply consult the _requirements.txt_ file in the _MotorControlGUI_ folder, which lists all the python modules requires to run the project.  
 
Requirements:  
*	Anaconda 3 
*	The project file (MotorControlGUI)   

In order to recreate the environment used for the project, simply download the _MotorControlGUI_ folder. Take note of the folder into which you download this file. Within the _MotorControlGUI_ folder, there should be a file called “environment.yml”. Once you have installed Anaconda, open your anaconda navigator by typing _anaconda navigator_ into the search bar. This opens a command prompt.  
  
To create the anaconda environment:   
  
        $ conda env create -f Your/Path/Here/MotorControlGUI/environment.yml  
  


Where _Your/Path/Here_ indicates the directories in which _MotorControlGUI_ was downloaded.  
  
For example  
  
        $ C:/Software/MotorControlGUI/environment.yml  

  
This creates a new anaconda environment. To see if it has been successfully created, use the command:  
 
        $ conda env list  

This prints all available anaconda directories, with a (*) symbol next to the active environment. By default, this is the base environment. Activate your new environment with the command:   

        $ conda activate motorGUI_env  

You are now ready to launch the project. If you simply want to run the application, use the following commands.  
  
        $ python Your/Path/Here/MotorControlGUI/app.py  

If you want to look at the source code, in the anaconda-supported IDE of your choice (Spyder is recommended for this project), open the _app.py_ file in the _MotorControlGUI_ folder. If you need to install an _IDE_, use the following command, and hit `[y]` on the keyboard when prompted:  
  
        $ conda install spyder  

You can then run this IDE in the current environment from the anaconda prompt by typing:  
  
        $ spyder Your/Path/Here/MotorControlGUI/app.py  


<br>  

  
***
  
<br>  
  
**[Back to Servo Drive Demo Platform Architecture](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Servo-Drive-Demo-Platform-Architecture)**
 
