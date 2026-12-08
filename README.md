# EXP 2 : Linear and Circular Convolution

## AIM: 

 To perform Linear and Circular Convolution for two given sequence using SCILAB. 

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM (Linear Convolution): 

~~~
clc;
clear;
clf();

x = [1 2 3 4];
h = [1 2 1];

N1 = length(x);
N2 = length(h);
N = N1 + N2 - 1;

y = zeros(1,N);

for n = 1:N
    for k = 1:N1
        j = n-k+1;
        if j >= 1 & j <= N2 then
            y(n) = y(n) + x(k)*h(j);
        end
    end
end

disp("Input Sequence x(n):");
disp(x);

disp("Impulse Sequence h(n):");
disp(h);

disp("Linear Convolution Output:");
disp(y);

n1 = 0:N1-1;
n2 = 0:N2-1;
n3 = 0:N-1;

scf(0);

subplot(3,1,1);
plot2d3(n1,x);
title("Input Sequence");
xlabel("n");
ylabel("x(n)");
xgrid();

subplot(3,1,2);
plot2d3(n2,h);
title("Impulse Sequence");
xlabel("n");
ylabel("h(n)");
xgrid();

~~~

## PROGRAM (Circular Convolution): 
~~~
clc;
clear;
clf();

x = [1 2 3 4];
h = [1 2 1 2];

N = 4;
y = zeros(1,N);

for m = 1:N
    for p = 1:N
        q = m-p;

        if q < 0 then
            q = q+N;
        end

        q = q+1;

        y(m) = y(m) + x(p)*h(q);
    end
end

disp("Input Sequence x(n):");
disp(x);

disp("Impulse Sequence h(n):");
disp(h);

disp("Circular Convolution y(n):");
disp(y);

scf(0);

subplot(3,1,1);
plot2d3(0:N-1,x);
title("Input Sequence");
xlabel("n");
ylabel("x(n)");

subplot(3,1,2);
plot2d3(0:N-1,h);
title("Impulse Sequence");
xlabel("n");
ylabel("h(n)");

subplot(3,1,3);
plot2d3(0:N-1,y);
title("Circular Convolution");
xlabel("n");
ylabel("y(n)");
~~~

## OUTPUT (Linear Convolution): 
<img width="678" height="577" alt="Screenshot 2026-12-08 190144" src="https://github.com/user-attachments/assets/01cedae0-1b10-4b4a-9c9a-820095003e4a" />

## OUTPUT (Circular Convolution): 
<img width="722" height="557" alt="Screenshot 2026-12-08 185701" src="https://github.com/user-attachments/assets/73f3e6ed-3400-4286-87a0-6105b4a89e30" />

## RESULT: 
Thus, Linear and Circular Convolution are successfully executed in scilab
