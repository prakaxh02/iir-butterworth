# EXP 3 : IIR-BUTTERWORTH-FITER-DESIGN

## AIM: 

 To design an IIR Butterworth filter  using SCILAB. 

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM (LPF): 
```
clc; close;

wp = input('Enter the pass band frequency (Radians )= ');
ws = input('Enter the stop band frequency (Radians )= ');
alphap = input('Enter the pass band attenuation (dB)= ');
alphas = input('Enter the stop band attenuation(dB)= ');
T = input('Enter the Value of sampling Time= ');
omegap = (2/T)*tan(wp/2);
omegas = (2/T)*tan(ws/2);

Ncalc = log10(((10^(0.1*alphas))-1)/((10^(0.1*alphap))-1)) / (2*log10(omegas/omegap));
N = ceil(Ncalc);

omegac = omegap / (((10^(0.1*alphap)) - 1)^(1/(2*N)));


disp("Computed (non-integer) N = " + string(Ncalc));
disp("Rounded N = " + string(N));
disp("Analog cutoff omegac = " + string(omegac));

hs = analpf(N, 'butt', [0,0], omegac); 
disp(hs);

z = poly(0, 'z'); 
Hz = horner(hs, (2/T)*((z-1)/(z+1)));
disp("Digital H(z) = ");
disp(Hz);

HW = frmag(Hz, 1024); 
w = 0:%pi/1023:%pi;
plot(w/%pi, abs(HW));
xlabel('Normalized Digital Frequency w');
ylabel('Magnitude');
title('Frequency Response of Butterworth IIR LPF');
```

## OUTPUT (LPF) :
<img width="760" height="726" alt="image" src="https://github.com/user-attachments/assets/64df81c6-ddcc-4ad9-8d53-b111c1e8a362" />



## RESULT: 
   Thus, design of Butterworth Low pass IIR filter waveform were plotted and output was verified.


