# EVALUATION-OF-RADAR-RANGE-USING-SCILAB
Evaluation of Radar Range using SCILAB: This experiment involves simulating the radar range equation using SCILAB to calculate the maximum detection range of a target based on transmitted power, antenna gain, target radar cross-section, and receiver sensitivity. It helps understand the factors affecting radar detection range and performance.
# Aim: 
To calculate the maximum range of a radar system using the Radar Range Equation and verify the results 
through SCILAB programming. 
# Theory: 
The Radar Range Equation is a fundamental formula used in radar system design to determine the maximum 
range at which a radar can detect a target. 
# Procedure 
1. Set Up the Environment: Ensure that SCILAB is installed and properly configured on your system.

2. Open SCILAB: Launch SCILAB and open the SciNotes editor to write the program.

3. Define the Radar Range Equation: Use the radar range equation to calculate the maximum detection range of the radar system.

4. Initialize Input Parameters: Define the radar system parameters such as transmitted power, transmitter gain, receiver gain, radar frequency, radar cross-section and minimum detectable power.

5. Calculate Wavelength: Calculate the wavelength of the transmitted signal using the radar frequency and the speed of light.

6. Calculate Maximum Radar Range: Substitute the given parameters into the radar range equation and calculate the maximum detection range.

7. Execute the Program: Run the SCILAB program and observe the calculated radar range.

8. Display the Output: Display the maximum radar detection range in metres or kilometres.

9. Verify the Result: Analyse the output and study the effect of different radar parameters on the maximum detection range.

# CODE
```
clc;
clear;
close;

c = 3e8;
lambda = 0.04;
sigma = 2;
Pmin = 1e-10;
Gr = 7;

Pt = 10:10:100;
Gt = 7;

Rmax1 = ((Pt .* Gt .* Gr .* (lambda^2) .* sigma) ./ ((4*%pi)^3 .* Pmin)).^(1/4);

disp("Rmax1 = ");
disp(Rmax1);

subplot(3,1,1);
plot(Pt,Rmax1);
xgrid();
title("Maximum Range vs Transmitted Power");
xlabel("Transmitted Power");
ylabel("Maximum Range");

Pt = 40;
Gt = 1:1:10;

Rmax2 = ((Pt .* Gt .* Gr .* (lambda^2) .* sigma) ./ ((4*%pi)^3 .* Pmin)).^(1/4);

disp("Rmax2 = ");
disp(Rmax2);

subplot(3,1,2);
plot(Gt,Rmax2);
xgrid();
title("Maximum Range vs Antenna Gain");
xlabel("Antenna Gain");
ylabel("Maximum Range");

Pt = 4;
Gt = 7;
Pmin = 1e-10:1e-9:10e-9;

Rmax3 = ((Pt .* Gt .* Gr .* (lambda^2) .* sigma) ./ ((4*%pi)^3 .* Pmin)).^(1/4);

disp("Rmax3 = ");
disp(Rmax3);

subplot(3,1,3);
plot(Pmin,Rmax3);
xgrid();
title("Maximum Range vs Minimum Detectable Power");
xlabel("Minimum Detectable Power");
ylabel("Maximum Range");
```
# TABULATION 
<img width="1070" height="1599" alt="image" src="https://github.com/user-attachments/assets/ebe38954-bed4-4f20-a42e-92e1e9e94a85" />

# MODEL GRAPH 
<img width="916" height="723" alt="image" src="https://github.com/user-attachments/assets/83102615-42e4-4e76-97a5-bba1e1812107" />

# RESULT
Thus, the range, gain and power are analysed and generated using scilab.
