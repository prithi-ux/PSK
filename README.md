# PSK
# Aim
Write a simple Python program for the modulation and demodulation of PSK and QPSK.
# Tools required
# Program
```

import numpy as np
import matplotlib.pyplot as plt
from scipy.signal import butter, lfilter

# Butterworth Low-Pass Filter
def butter_lowpass_filter(data, cutoff, fs, order=5):
    nyquist = 0.5 * fs
    normal_cutoff = cutoff / nyquist

    b, a = butter(order, normal_cutoff, btype='low')
    return lfilter(b, a, data)


# Parameters
fs = 1000                  # Sampling frequency
f_carrier = 50             # Carrier frequency
bit_rate = 10              # Data rate (bits per second)
T = 1                      # Total time duration

t = np.linspace(0, T, int(fs * T), endpoint=False)


# Generate Binary Message Signal
np.random.seed(42)
bits = np.random.randint(0, 2, bit_rate)

bit_duration = fs // bit_rate
message_signal = np.repeat(bits, bit_duration)


# Generate Carrier Signal
carrier = np.sin(2 * np.pi * f_carrier * t)


# BPSK Modulation
# Binary 0 -> 0 degree phase
# Binary 1 -> 180 degree phase

psk_signal = np.sin(
    2 * np.pi * f_carrier * t + np.pi * message_signal
)


# BPSK Demodulation
# Multiply modulated signal with carrier

demodulated = psk_signal * carrier


# Apply Low-Pass Filter
filtered_signal = butter_lowpass_filter(
    demodulated, f_carrier, fs
)


# Decode Binary Data
# Sample at the middle of each bit interval

sample_points = np.arange(
    bit_duration // 2,
    len(filtered_signal),
    bit_duration
)

decoded_bits = (
    filtered_signal[sample_points] < 0
).astype(int)


# Display Results
print("Original Bits: ", bits)
print("Decoded Bits:  ", decoded_bits)


# Plotting
plt.figure(figsize=(12, 8))

# 1. Message Signal
plt.subplot(4, 1, 1)
plt.plot(t, message_signal, color='blue')
plt.title('Message Signal')
plt.ylabel('Amplitude')
plt.grid(True)


# 2. Carrier Signal
plt.subplot(4, 1, 2)
plt.plot(t, carrier, color='green')
plt.title('Carrier Signal')
plt.ylabel('Amplitude')
plt.grid(True)


# 3. BPSK Modulated Signal
plt.subplot(4, 1, 3)
plt.plot(t, psk_signal, color='red')
plt.title('BPSK Modulated Signal')
plt.ylabel('Amplitude')
plt.grid(True)


# 4. Decoded Bits
plt.subplot(4, 1, 4)
plt.step(
    np.arange(len(decoded_bits)),
    decoded_bits,
    color='red',
    marker='x',
    where='mid'
)
plt.title('Demodulated / Decoded Bits')
plt.xlabel('Bit Index')
plt.ylabel('Bit Value')
plt.yticks([0, 1])
plt.grid(True)


plt.tight_layout()
plt.show()
```
# Output Waveform

<img width="1487" height="532" alt="image" src="https://github.com/user-attachments/assets/2e437d96-280f-4025-ac7f-7147817653af" />
<img width="1480" height="511" alt="image" src="https://github.com/user-attachments/assets/85a3de4e-b1f0-44e8-8e3e-f91e112711af" />


# Results

<img width="379" height="59" alt="image" src="https://github.com/user-attachments/assets/5ae6848e-9925-4a9b-931f-b476a451d6bb" />

```
# Hardware experiment output waveform.
