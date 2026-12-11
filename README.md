# Matlab_Intro
An introduction to using Matlab. First readme code with explanations to get you started.

**Start with MATLAB as an interactive calculator, then move into vectors, plots, and a simple dynamic system.** You can enter these in the Command Window or put them in a new script and run sections individually.

**1. Variables and calculations**

```matlab
mass = 2;           % kg
force = 6;          % newtons
acceleration = force / mass;

disp(acceleration)
```

A semicolon suppresses printed output. `%` begins a comment. Variable names are case-sensitive.

**2. Vectors and plotting**

Create a time vector, calculate an exponential, and plot it:

```matlab
t = 0:0.01:5;       % Start : increment : end
tau = 1;           % Time constant, seconds

y = 1 - exp(-t/tau);

plot(t, y)
grid on
xlabel('Time (s)')
ylabel('Response')
title('First-order response')
```

The equation is

<img width="282" height="58" alt="image" src="https://github.com/user-attachments/assets/cc6b9a56-f8ce-4c32-97f8-40a4e59a7f3f" />


At \(t=\tau\), the response reaches about **63.2%** of its final value. Try `tau = 0.5` and then `tau = 2` to see how it changes.

**3. Element-by-element operations**

MATLAB distinguishes matrix operations from operations on individual elements:

```matlab
x = [1 2 3 4];

squares = x.^2;     % Square each element
products = x.*x;    % Multiply corresponding elements
```

| Operator | Meaning |
|---|---|
| `*` | Matrix multiplication |
| `.*` | Element-by-element multiplication |
| `^` | Matrix power |
| `.^` | Element-by-element power |
| `/` | Matrix right division |
| `./` | Element-by-element division |

That dot is one of the most useful details to learn early.

**4. Your first control-related model: an RC circuit**

For a resistor feeding a capacitor:

<img width="255" height="79" alt="image" src="https://github.com/user-attachments/assets/9db2e809-0fe6-4bd6-95cd-28acb9c7ce6d" />

For an initially discharged capacitor and a constant input \(V_0\):

<img width="277" height="66" alt="image" src="https://github.com/user-attachments/assets/c9d0e419-2e51-4da0-82e6-fed5a0afbcb5" />


```matlab
R = 1000;          % ohms
C = 100e-6;        % farads
V0 = 5;           % volts

tau = R*C;
t = 0:tau/100:5*tau;

vout = V0*(1 - exp(-t/tau));

plot(t, vout)
grid on
xlabel('Time (s)')
ylabel('Capacitor voltage (V)')
title('RC circuit: 5 V step input')
```

**Experiment:** Double `R`, rerun, and explain why the response slows while its final voltage remains unchanged.

**5. Solve that same circuit numerically**

MATLAB’s `ode45` solves ordinary differential equations. Rearrange the circuit equation:

<img width="248" height="75" alt="image" src="https://github.com/user-attachments/assets/5672e7db-1797-4b49-a7b7-30b2eb40517a" />


```matlab
% Uses R, C, V0, and tau from the previous example.
dvdt = @(t, v) (V0 - v)/(R*C);

[t_num, v_num] = ode45(dvdt, [0 5*tau], 0);

plot(t_num, v_num, 'o')
hold on
plot(t, vout, '-')
hold off

grid on
xlabel('Time (s)')
ylabel('Voltage (V)')
legend('Numerical solution', 'Analytical solution', ...
       'Location', 'best')
```

Here, `@(t,v)` defines an **anonymous function**. The final `0` in `ode45(...)` specifies the initial capacitor voltage.

These examples use base MATLAB. Later, if your work license includes **Control System Toolbox**, you can represent the circuit directly by its transfer function:

<img width="289" height="89" alt="image" src="https://github.com/user-attachments/assets/13b378fe-2cff-4d32-a440-7e8611352f55" />

with zero initial conditions:

```matlab
s = tf('s');
G = 1/(R*C*s + 1);

step(V0*G)
grid on
```

A good learning progression is **vectors and plots → differential equations → transfer functions → feedback → PID and stability → discrete-time control**. Your RC example connects the first several steps using one familiar physical system.


# Linear Algebra 

**Linear algebra is central to MATLAB**, and it connects directly to control theory through state-space models.

Here are several examples you can enter in order.

**1. Vectors, matrices, and transpose**

```matlab
v = [1; 2; 3];       % Column vector
w = [4; 5; 6];

A = [2 1 0;
     0 3 1;
     1 0 2];

v_transpose = v.';   % Transpose: column becomes row

dot_product = v.'*w; % Scalar: 32
outer_product = v*w.'; % 3-by-3 matrix

y = A*v;            % Matrix-vector multiplication
```

For complex values, `v'` is the **conjugate transpose**, while `v.'` transposes without conjugating.

**2. Solve simultaneous equations**

Consider:

\[
\begin{aligned}
3x+2y&=12,\\
x-y&=1.
\end{aligned}
\]

Write this as:

\[
A\mathbf{x}=\mathbf{b}.
\]

```matlab
A = [3  2;
     1 -1];

b = [12; 1];

solution = A\b
```

Expected:

```text
solution =
    2.8000
    1.8000
```

Check the residual:

```matlab
residual = A*solution - b
```

It should be zero, apart from possible floating-point rounding.

**Use `A\b` to solve systems**, rather than explicitly calculating `inv(A)*b`.

**3. Visualize a matrix transforming a circle**

A matrix can stretch, rotate, reflect, or shear vectors.

```matlab
theta = linspace(0, 2*pi, 300);
circle = [cos(theta);
          sin(theta)];

A = [2 1;
     0 1];

transformed = A*circle;

plot(circle(1,:), circle(2,:), '--')
hold on
plot(transformed(1,:), transformed(2,:), 'LineWidth', 2)
hold off

axis equal
grid on
xlabel('x')
ylabel('y')
legend('Original circle', 'Transformed circle')
```

`circle(1,:)` means **row 1, all columns**.

Try replacing `A` with a rotation matrix:

```matlab
angle = pi/4;

A = [cos(angle) -sin(angle);
     sin(angle)  cos(angle)];
```

A circle looks unchanged under rotation, so also transform an individual vector to see the rotation:

```matlab
A*[1; 0]
```

**4. Eigenvalues and eigenvectors**

An eigenvector keeps its direction under a matrix transformation, though it may scale or reverse:

\[
A\mathbf v=\lambda\mathbf v.
\]

```matlab
A = [2 1;
     1 2];

[V, D] = eig(A);

eigenvalues = diag(D)
eigenvectors = V

check = A*V - V*D
```

The eigenvalues are **1 and 3**; MATLAB may return them in either order. Each column of `V` corresponds to the eigenvalue in the same position on the diagonal of `D`.

**5. Connect eigenvalues to a physical control model**

For an unforced mass–spring–damper system:

<img width="234" height="76" alt="image" src="https://github.com/user-attachments/assets/18464c35-0ecb-42bf-ba52-944897e6b6ab" />

Define the state:

<img width="374" height="97" alt="image" src="https://github.com/user-attachments/assets/fad55789-6358-426b-b5d4-52e44db63ed0" />


```matlab
m = 1;            % kg
c = 2;            % N*s/m
k = 5;            % N/m

A = [0     1;
    -k/m  -c/m];

poles = eig(A)    % Expected: -1 ± 2i

z0 = [1; 0];      % Initial position 1 m, velocity 0 m/s

[t, z] = ode45(@(t,z) A*z, [0 10], z0);

plot(t, z(:,1))
grid on
xlabel('Time (s)')
ylabel('Position (m)')
title('Mass-spring-damper free response')
```

The **negative real parts** produce decay; the **imaginary parts** produce oscillation. For a continuous-time linear system, all eigenvalues having strictly negative real parts means asymptotic stability.

Try changing `c` to `0` and then `6`, and compare both `eig(A)` and the plotted motion. That gives you a direct connection between **a matrix, its eigenvalues, and physical behavior**.
