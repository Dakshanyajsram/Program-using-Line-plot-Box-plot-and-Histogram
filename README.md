<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/a64eb8e4-4031-4276-a64b-6a34e07e2db8" /># Program-using-Line-plot-Box-plot-and-Histogram

import numpy as np
import matplotlib.pyplot as plt

np.random.seed(0)
x = np.arange(0, 10, 0.1)
y = np.sin(x) + np.random.normal(0, 0.1, len(x))
data_box = np.random.normal(0, 1, 100)
data_hist = np.random.randn(1000)

plt.figure(figsize=(15, 5))

# line plot
plt.subplot(1, 3, 1)
plt.plot(x, y)
plt.title("Line Plot")
plt.xlabel("Time")
plt.ylabel("Amplitude")
plt.grid(True)

# box plot
plt.subplot(1, 3, 2)
plt.boxplot(data_box)
plt.title("Box Plot")

# histogram
plt.subplot(1, 3, 3)
plt.hist(data_hist, bins=30)
plt.title("Histogram")
plt.xlabel("Value")
plt.ylabel("Frequency")

plt.tight_layout()
plt.show()


Output:

<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/153167da-e5ab-4ec7-be14-9af835ce007e" />
