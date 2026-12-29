<p align="center">
  <img src="docs/images/readme/icon.svg" width="132" alt="ECG R-wave detectors for C++ icon">
</p>

<h1 align="center">ECG R-wave detectors for C++</h1>

<p align="center">
  Locate R peaks in an ECG stream, one sample at a time.
</p>

<p align="center">
  <img alt="C++ 14" src="https://img.shields.io/badge/C%2B%2B-14-00599C?logo=cplusplus&amp;logoColor=white">
  <img alt="CMake 3.17+" src="https://img.shields.io/badge/CMake-3.17%2B-326E88?logo=cmake&amp;logoColor=white">
  <a href="LICENSE"><img alt="License GPL v3" src="https://img.shields.io/badge/License-GPL%20v3-228363"></a>
</p>

## The idea

When samples arrive one at a time, the detector has to remember what it saw a moment ago. Create one detector per stream, set the sampling frequency in hertz, and feed it the samples in order.

Choose [Engelse and Zeelenberg](realtime/DetectorEngZeeRealTime.h) or [Pan and Tompkins](realtime/DetectorPanTompkins.h). Each header includes the reference for its algorithm. The [Kotlin implementation](https://github.com/Foxpace/Kotlin-Ecg-Detectors) also supports complete recordings.

## Build the example

From the repository root, build the executable defined in [CMakeLists.txt](CMakeLists.txt).

```sh
cmake -S . -B build
cmake --build build
```

## Process a stream

```cpp
#include "realtime/Detectors.h"
#include <vector>

std::vector<int> findPeaks(const std::vector<double>& samples, double sampleRateHz) {
    DetectorEngZeeRealTime detector(sampleRateHz);
    std::vector<int> peaks;
    for (double sample : samples) {
        const int index = detector.processSample(sample);
        if (index != -1) {
            peaks.push_back(index);
        }
    }
    return peaks;
}
```

A return value of `-1` means there is no new detection. Use the returned sample index for each peak. Detections can arrive out of order, so sort the indices if you need chronological output. Call `reset()` between recordings or create a new detector when the sampling rate changes.

## Credits and limitations

The streaming algorithms draw on [py-ecg-detectors](https://github.com/berndporr/py-ecg-detectors) by Luis Howell and Bernd Porr ([DOI 10.5281/zenodo.3353396](https://doi.org/10.5281/zenodo.3353396), GPL-3.0). This project is independent of the original authors.

[Bernd Porr’s IIR1](https://github.com/berndporr/iir1) supplies the Butterworth filters under its [MIT license](https://github.com/berndporr/iir1/blob/master/COPYING). Filtering and rounding differences can change the results. This repository does not include heart rate variability analysis or a validation suite.

## License

[GNU General Public License v3.0](LICENSE)
