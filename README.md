# awesome-gnss with stars

##### Community list of open-source Global Navigation Satellite System (GNSS) software and resources :satellite:

Have something to add or change? Open a [pull request](https://github.com/barbeau/awesome-gnss/pulls) or [issue](https://github.com/barbeau/awesome-gnss/issues).

*This is a community resource for informational use only - listing of a project/product does not imply endorsement.*

## Contents

* [Android apps (open-source)](#android-apps-open-source)
* [iOS apps (open-source)](#ios-apps-open-source)
* [Desktop tools (open-source)](#desktop-tools-open-source)
* [Desktop tools (proprietary)](#desktop-tools-proprietary)
* [Web tools (open-source)](#web-tools-open-source)
* [Web tools (proprietary)](#web-tools-proprietary)
* [Libraries and interfaces](#libraries-and-interfaces)
* [Data](#data)
* [Social media](#social-media)
* [Blogs](#blogs)
* [Wikis](#wikis)
* [Videos](#videos)
* [Articles](#articles)
* [Peer-reviewed publications](#peer-reviewed-publications)
* [Books](#books)
* [Lists](#lists)

### Android apps (open-source)

* **GPSTest** ([Google Play](https://play.google.com/store/apps/details?id=com.android.gpstest), [F-Droid](https://f-droid.org/packages/com.android.gpstest.osmdroid/), [Source code](https://github.com/barbeau/gpstest) ⭐ 2,520 | 🐛 109 | 🌐 Kotlin | 📅 2027-01-01) - Supports dual-frequency GNSS for GPS, GLONASS, QZSS, BeiDou/COMPASS, Galileo, IRNSS, as well as various SBAS systems. Supports measuring accuracy using a ground truth location and file logging for NMEA, raw measurements, navigation messages, and location data. Logs are compatible with Google's [GPS Measurement Tools](https://github.com/google/gps-measurement-tools) ⭐ 857 | 🐛 6 | 🌐 Java | 📅 2026-12-31 suite to [visualize data](https://developer.android.com/guide/topics/sensors/gnss#analyze).
* **GNSSLogger** ([Source code](https://github.com/google/gps-measurement-tools#gnsslogger) ⭐ 857 | 🐛 6 | 🌐 Java | 📅 2026-12-31) - Log raw measurements for visualization in Google's [GPS Measurement Tools](https://github.com/google/gps-measurement-tools) ⭐ 857 | 🐛 6 | 🌐 Java | 📅 2026-12-31 suite. No longer maintained by Google. A proprietary Google fork of the project can be downloaded from Google Play [here](https://play.google.com/store/apps/details?id=com.google.android.apps.location.gps.gnsslogger).
* **BasicAirData GPS Logger** ([Google Play](https://play.google.com/store/apps/details?id=eu.basicairdata.graziano.gpslogger), [Source code](https://github.com/BasicAirData/GPSLogger) ⭐ 523 | 🐛 66 | 🌐 Java | 📅 2026-11-17) - A GPS logger for Android mobile devices.
* **GNSS Compare** ([Google Play](https://play.google.com/store/apps/details?id=com.galfins.gnss_compare), [Documentation](https://gnss-compare.readthedocs.io), [Source code](https://github.com/TheGalfins/GNSS_Compare) ⭐ 73 | 🐛 3 | 🌐 Java | 📅 2019-05-22) - Supporting calculating positions from raw measurements for GPS and Galileo. Beta support for dual-frequency.
* [react-native-gnss-status-checker](https://github.com/vijayanandof/react-native-gnss-status-checker) ⭐ 26 | 🐛 0 | 🌐 TypeScript | 📅 2025-09-01 - A React Native module to check GNSS status and satellite information on Android, including NavIC and dual-frequency GPS support.
* **RTKGPS+** <DEL>([Google Play](https://play.google.com/store/apps/details?id=gpsplus.rtkgps))</DEL> - Android frontend of [RTKLIB](\(http://www.rtklib.com/\)).
* **Sat Stat** ([F-Droid](https://f-droid.org/packages/com.vonglasow.michael.satstat/), [Source code](https://gitlab.com/mvglasow/satstat)) - Android Location, Sensor and Radio Network Status.

### iOS apps (open-source)

* **Overland-iOS** ([App Store](https://apps.apple.com/us/app/overland-gps-tracker/id1292426766), [Source code](https://github.com/aaronpk/Overland-iOS) ⭐ 761 | 🐛 15 | 🌐 Swift | 📅 2026-11-29) - An experiment at gathering data from an iPhone to test the Core Location API and its various settings.
* **Open GPX Tracker** ([App Store](https://apps.apple.com/app/open-gpx-tracker/id984503772), [Source code](https://github.com/merlos/iOS-Open-GPX-Tracker) ⭐ 727 | 🐛 79 | 🌐 Swift | 📅 2026-08-25) -  Open source GPX tracker app written in Swift.

### Desktop tools (open-source)

* **RTKLIB** ([Download](http://www.rtklib.com/), [Source code](https://github.com/tomojitakasu/RTKLIB) ⭐ 3,197 | 🐛 461 | 🌐 C | 📅 2024-05-28) - An Open Source Program Package for GNSS Positioning. Has a companion Android app [RTKGPS+](https://play.google.com/store/apps/details?id=gpsplus.rtkgps). Supports Windows.
* **GNSS-SDR** ([Download](https://gnss-sdr.org/), [Source code](https://github.com/gnss-sdr/gnss-sdr) ⭐ 2,364 | 🐛 249 | 🌐 C++ | 📅 2026-12-28) - An open source GNSS software defined receiver. Supports Linux, Mac, and Windows.
* **Google's GPS Measurement Tools suite** ([Download](https://github.com/google/gps-measurement-tools/releases) ⭐ 857 | 🐛 6 | 🌐 Java | 📅 2026-12-31, [Source code](https://insidegnss.com/gnss-analysis-tools-from-google/)) - Desktop companion app for GNSSLogger to visualize and analyze raw measurements. Supports Windows, Mac, and Linux.
* **GraphGNSSLib** ([Source code](https://github.com/weisongwen/GraphGNSSLib) ⭐ 636 | 🐛 8 | 🌐 C | 📅 2022-12-29) - An Open-source Package for GNSS Positioning and Real-time Kinematic Using Factor Graph Optimization.
* **Ginan** ([Source code](https://github.com/GeoscienceAustralia/ginan) ⭐ 368 | 🐛 40 | 🌐 C++ | 📅 2026-09-16) - A processing package being developed by [Geoscience Australia](http://www.ga.gov.au/) to provide real-time corrections to positioning data from the Global Navigation Satellite System (GNSS) constellations.
* **GPSTk** ([Download](http://www.gpstk.org), [Source code](https://github.com/SGL-UT/GPSTk) ⚠️ Archived) - C++ open source library and a suite of applications for GPS processing problems.
* **gnssrefl** ([Source code](https://github.com/kristinemlarson/gnssrefl) ⭐ 230 | 🐛 5 | 🌐 Python | 📅 2026-12-30) - Open source GNSS software in python that supports estimation of water levels, soil moisture, and snow depth from reflected GNSS signals. Supports linux, Mac, and Windows (via docker).
* [FGI-GSRx](https://www.maanmittauslaitos.fi/en/fgi-gsrx-os) ([Source code](https://github.com/nlsfi/FGI-GSRx) ⭐ 204 | 🐛 14 | 🌐 MATLAB | 📅 2026-12-08) - An open-source software receiver in MATLAB used to develop, test and validate novel receiver processing algorithms for robust, resilient and precise Position, Navigation and Timing (PNT). Developed by the Finnish Geospatial Research Institute (FGI).
* [gtsam\_gnss](https://github.com/taroz/gtsam_gnss) ⭐ 141 | 🐛 3 | 🌐 C++ | 📅 2026-05-23 - A set of custom factors and MATLAB wrappers that use [GTSAM](https://github.com/borglab/gtsam) ⭐ 3,848 | 🐛 10 | 🌐 Jupyter Notebook | 📅 2027-01-01 for GNSS processing.
* [ge-gnss-visibility](https://github.com/taroz/ge-gnss-visibility) ⭐ 138 | 🐛 2 | 🌐 MATLAB | 📅 2025-03-24 - Generates virtual fisheye zenith images from Google Earth at arbitrary locations and automatically determines GNSS visibility
* **RINEX-Cli** ([Download](https://github.com/georust/rinex/releases) ⭐ 133 | 🐛 33 | 🌐 Rust | 📅 2026-12-29) - An Open-source application to process RINEX data. It integrates several post processing algorithms,
  a Precise Position solver (SPP/PPP) and the formation of CGGTTS (special PVT) solutions for remote clock comparison. **RINEX-Cli** is the 100% open-source combination of **teqc**, **Anubis** and **gLAB**.
* [gsdc2023](https://github.com/taroz/gsdc2023) ⭐ 118 | 🐛 3 | 🌐 MATLAB | 📅 2025-01-15 - Code for the [Google Smartphone Decimeter Challenge 2023](https://www.kaggle.com/competitions/smartphone-decimeter-2023) submission "An Open-Source Factor Graph Optimization Package for GNSS and IMU Integration in Smartphones" on Kaggle.
* **Android GNSS Logger to RINEX converter** ([Source code](https://github.com/rokubun/android_rinex) ⭐ 105 | 🐛 7 | 🌐 Python | 📅 2024-06-24) - A Python script that converts raw measurements in the CSV format supported by [GnssLogger](https://github.com/google/gps-measurement-tools#gnsslogger) ⭐ 857 | 🐛 6 | 🌐 Java | 📅 2026-12-31 and [GPSTest](https://github.com/barbeau/gpstest) ⭐ 2,520 | 🐛 109 | 🌐 Kotlin | 📅 2027-01-01 to the RINEX format.
* [MatRTKLIB](https://github.com/taroz/MatRTKLIB) ⭐ 102 | 🐛 2 | 🌐 MATLAB | 📅 2025-03-08 - A MATLAB wrapper for [RTKLIB](https://github.com/tomojitakasu/RTKLIB) ⭐ 3,197 | 🐛 461 | 🌐 C | 📅 2024-05-28 and various processes required for actual GNSS analysis and research.
* [goGPS project](https://gogps-project.github.io/) - An open-source software package designed to improve the positioning accuracy of low-cost GPS devices by relative positioning. There are several versions, including [goGPS\_Java](https://github.com/goGPS-Project/goGPS_Java) ⭐ 66 | 🐛 14 | 🌐 Java | 📅 2025-03-13 and [goGPS\_MATLAB](https://github.com/goGPS-Project/goGPS_MATLAB) ⭐ 328 | 🐛 28 | 🌐 MATLAB | 📅 2025-05-28.
* [ge-drive-visualizer](https://github.com/taroz/ge-drive-visualizer) ⭐ 63 | 🐛 0 | 🌐 MATLAB | 📅 2025-03-24 - Visualizes the results of robot and vehicle position and pose estimation and lidar observations using Google Earth
* [GPSPACE](https://github.com/CGS-GIS/GPSPACE) ⚠️ Archived - Fortran script for Precise Point Positioning.
* [pygnsslab](https://github.com/PyGnssLab/pygnsslab) ⭐ 38 | 🐛 0 | 🌐 Python | 📅 2027-01-01 - Modular, Python-based GNSS tools and libraries including RINEX reading & conversion tools, PPP and PPP-AR processing engines, and real-time GNSS data stream support.
* **prx** ([Source code](https://github.com/jtec/prx) ⭐ 25 | 🐛 25 | 🌐 Python | 📅 2026-12-22) - Reads a RINEX 3.05 observation file and outputs a CSV file.
* **BUAA-RINEX-Convertor** ([Source code](https://github.com/Jia-le-wang/BUAA-RINEX-Convertor) ⭐ 20 | 🐛 1 | 🌐 C++ | 📅 2024-10-29) - Converts .txt log files collected by GnssLogger to the RINEX format.
* **TinkerRTKWiFiNetwork** ([Source code](https://github.com/Tinkerbug-Robotics/TinkerRTKWiFiNetwork) ⭐ 11 | 🐛 2 | 🌐 C++ | 📅 2023-10-07) - Arduino sketches for the TinkerRTK base station and rover communicating over a WiFi network.
* **Anubis** ([Download](https://gnutsoftware.com/software/anubis)) - Quality checks for GNSS data in RINEX2/3 format. Basic version is free and open-source, Pro and Real-time features available at a cost.
* **BKG Ntrip Client (BNC)** ([Download](https://igs.bkg.bund.de/ntrip/bnc)) - BNC is an open-source multi-stream client designed for a variety of real-time GNSS applications. It was primarily designed for receiving data streams from any Ntrip supporting Broadcaster. It can compute a real-time Precise Point Positioning (PPP) solution from RTCM streams or RINEX files. See related open-source tools for Ntrip on [this page](http://software.rtcm-ntrip.org/).
* **EGNOS Toolkit** ([Download](https://sourceforge.net/projects/libegnos/files/), [Source code](https://sourceforge.net/projects/libegnos/))-  A set of tools to work with Satellite-Based Augmentation Systems (SBAS), specially EGNOS. Support Linux.
* [gnss\_lib\_py](https://gnss-lib-py.readthedocs.io/en/latest/index.html#) - A modular Python tool for parsing, analyzing, and visualizing Global Navigation Satellite Systems (GNSS) data and state estimates by the Stanford NAV Lab.
* **RNXCMP** ([Download](https://terras.gsi.go.jp/ja/crx2rnx.html)) - Open source software for Hatanaka compression/restoration of RINEX observation files.

### Desktop tools (proprietary)

* **AnyLocate** ([Download](https://anylocate.app)) - Software-defined GNSS signal simulator that drives a commodity SDR (HackRF, bladeRF, LimeSDR, ADALM-Pluto, USRP). Generates GPS, Galileo, GLONASS and BeiDou signals in real time, supports moving trajectories, and can record and replay live sky signals. Free tier available, paid tiers for longer daily runtime and additional constellations.
* **GFZRNX - RINEX GNSS Data Conversion and Manipulation Toolbox** [Download](https://dataservices.gfz-potsdam.de/panmetaworks/showshort.php?id=escidoc:1577894) - Supports various translation, conversion, and quality check operations on RINEX data.
* **gLAB Lab** ([Download](https://gage.upc.es/gLAB/)) - Performs precise modeling of GNSS observables (pseudorange and carrier phase) at the centimetre level, allowing both standalone GPS positioning and PPP. Supports RINEX-3.00, SP3, ANTEX and SINEX, as well as GPS, Galileo, and GLONASS. Developed under an European Space Agency (ESA) contract by the Universitat Politecnica de Catalunya (UPC). Free to download.
* **teqc** ([Download](https://www.unavco.org/software/data-processing/teqc/teqc.html)) - Translation, editing, and quality check of GNSS data in native and in RINEX/BINEX formats. Free to download. End-of-life as of February 25, 2019.

### Web tools (open-source)

* [Kestrel Autonomy](https://kestrel-autonomy.com/gps-denied-drone-simulator) ([Source code](https://github.com/Darthh/kestrel-autonomy) ⭐ 13 | 🐛 1 | 🌐 C++ | 📅 2027-01-01) - Browser-based UAV simulator for GPS outages and GNSS pseudorange faults. Compare estimated and true positions and examine receiver autonomous integrity monitoring (RAIM). MIT license.
* [Hudhud](https://farsec.com.pk/drone-security-tools.html) ([Source code](https://github.com/farsecpk/hudhud) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2026-12-31) - Browser-based drone and receiver log checker for signs of GNSS spoofing and jamming. Reads u-blox .ubx, PX4 .ulg, ArduPilot .bin and MAVLink .tlog files on the user's device. MIT license.
* [Heliograph](https://acpatrick.github.io/heliograph/) ([Source code](https://github.com/acpatrick/heliograph-live) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-12-29) - Live map of RTK reliability during solar storms across the lower 48 US states, from hourly RTK runs between pairs of NOAA CORS stations, with a 2-day outlook and past storm reports. Source available under the PolyForm Noncommercial license.

### Web tools (proprietary)

* [GNSS-Radar](https://github.com/taroz/GNSS-Radar) ⭐ 102 | 🐛 3 | 🌐 JavaScript | 📅 2026-12-14 - GNSS coverage simulator over time for any given location. *(Note: Original website <http://www.taroz.net/GNSS-Radar.html> is no longer available)*
* [FixFinder](https://findrtk.com) - Directory of US RTK/NTRIP correction networks by state, free and paid, with a coverage check by address.
* [HowToCreate GPS/GNSS log file parser](http://www.howtocreate.co.uk/tutorials/jsexamples/gnsslogparser.html) - Upload gnss\_log output from GPSTest or Google's GnssLogger, or a CSV file containing the same columns. The tool processes the data, and applies a static Kalman filter to refine the position of the GNSS device, much better than basic averaging, since it can use the estimated accuracy for weighting.
* [PosFlow GNSS Tools](https://posflow.ai/tools) - Free client-side GNSS engineering utilities (RINEX 2/3/4 header & ANTEX radome inspector, NMEA-0183 XOR/GeoJSON parser, RTCM 3 CRC-24Q/ARP frame decoder, GPS Week/DOY/RINEX 3 filename converter) running locally without file uploads, plus cloud RINEX QC, format conversion, and PPP/PPK workflows.

### Libraries and interfaces

* [FusionCore](https://github.com/manankharwar/fusioncore) ⭐ 393 | 🐛 51 | 🌐 C++ | 📅 2026-11-19 - A ROS 2 UKF fusing GPS, IMU, and wheel odometry with adaptive noise estimation and outlier rejection for robust outdoor robot localization.
* [libgnss++](https://github.com/rsasaki0109/gnssplusplus-library) ⭐ 279 | 🐛 1 | 🌐 C++ | 📅 2027-01-01 - A modern C++20 GNSS toolkit for SPP, RTK, and PPP positioning, with Python bindings, Docker, and ROS 2 support.
* [GeoRust - RINEX](https://github.com/georust/rinex) ⭐ 133 | 🐛 33 | 🌐 Rust | 📅 2026-12-29 - RINEX files parsing and generation as a Rust library. Python bindings are under development.
* [GeoRust - SINEX](https://github.com/georust/rinex/tree/main/sinex) ⭐ 133 | 🐛 33 | 🌐 Rust | 📅 2026-12-29 - SINEX files parsing.
* [GeoRust - SP3](https://github.com/georust/rinex/tree/main/sp3) ⭐ 133 | 🐛 33 | 🌐 Rust | 📅 2026-12-29 - SP3 Precise Orbits by IGS - files parsing and processing in Rust.
* [gnss\_gpu](https://github.com/rsasaki0109/gnss_gpu) ⭐ 99 | 🐛 0 | 🌐 Python | 📅 2026-12-09 - GPU-accelerated GNSS positioning for dense urban areas, using CUDA particle filters with NLOS rejection based on ray tracing against 3D city models.
* [RTK - Rust](https://github.com/rtk-rs/gnss-rtk) ⭐ 86 | 🐛 21 | 🌐 Rust | 📅 2026-12-17 - Precise Positioning in Rust.
* [tightly-coupled-gnss-imu-fgo](https://github.com/inuex35/tightly-coupled-gnss-imu-fgo) ⭐ 30 | 🐛 1 | 🌐 Python | 📅 2027-01-01 - Tightly-coupled GNSS RTK + IMU on GTSAM factor graphs: double-differenced code/carrier with LAMBDA ambiguity resolution and fix-and-hold, IMU preintegration, and between-satellite single-differenced Doppler. Results are reproducible end-to-end on the open PPC-Dataset urban Tokyo drives.
* [ESP32-GPS](https://github.com/mrichar1/esp32-gps) ⭐ 24 | 🐛 2 | 🌐 Python | 📅 2027-01-01 - ESP32 GPS Controller, with support for USB Serial, Bluetooth, RTK Corrections, NTRIP Caster/Server/Client and ESP-Now forwarding.
* [sidereon](https://github.com/neilberkman/sidereon) ⭐ 22 | 🐛 0 | 🌐 Rust | 📅 2027-01-01 - One engine for GNSS positioning (SPP/RTK/PPP), astrodynamics (SGP4, conjunction, covariance propagation), and the data formats (RINEX 2/3/4, RTCM 3 MSM, SP3, NTRIP, NMEA, RINEX QC), with native Rust, Python, C, WebAssembly, and Elixir interfaces over a single Rust core. Cross-validated against Vallado, IGS, IERS, teqc, RTKLIB, and PROJ; in-browser demo at <https://sidereon.dev>.
* [CGGTTS](https://github.com/gwbres/cggtts) ⭐ 19 | 🐛 4 | 🌐 Rust | 📅 2026-12-29 - support for CGGTTS (special PVT) solutions in Rust. Includes both a file parser and a sky tracker for CGGTTS track scheduling.
  CGGTTS is used in remote clock comparison, by mean of common satellite vehicle in sight.
* [earth-gravitational-model](https://github.com/barbeau/earth-gravitational-model) ⭐ 18 | 🐛 0 | 🌐 Java | 📅 2021-10-06 - A lightweight port of the GeoTools [EarthGravitationalModel](http://docs.geotools.org/latest/javadocs/org/geotools/referencing/operation/transform/EarthGravitationalModel.html) as a Java library to convert WGS84 (GNSS) altitude to EGM84 (height above mean sea level). Can be used on Android without requiring the entire GeoTools suite.
* [ntripstreams](https://github.com/stenseng/ntripstreams) ⭐ 16 | 🐛 1 | 🌐 Python | 📅 2026-09-06 - Python interface to transfer GNSS and related data between GNSS instruments, Ntrip caster and users using the [Ntrip protocol](https://gssc.esa.int/wp-content/uploads/2018/07/NtripDocumentation.pdf).
* [GNSS - Rust](https://github.com/rtk-rs/gnss-rs) ⭐ 11 | 🐛 2 | 🌐 Rust | 📅 2026-11-18 - GNSS definitions in Rust. Includes detailed SBAS support.
* [giulioscattolin/google-gnss-logger](https://github.com/giulioscattolin/google-gnss-logger) ⭐ 8 | 🐛 0 | 🌐 Java | 📅 2021-10-24 - A Java library that facilitates reading, writing and processing of sensor events and raw GNSS measurements encoded according to the Google's [GNSS Logger](https://play.google.com/store/apps/details?id=com.google.android.apps.location.gps.gnsslogger) application format.
* [GekkZero](https://github.com/GekkGo/gekkzero) ⭐ 7 | 🐛 48 | 🌐 Rust | 📅 2027-01-01 - Rust library that combines GNSS fixes with inertial measurements to estimate vehicle position during signal outages. Includes sensor log replay and an [interactive tunnel simulation](https://zero.gekkgo.com/).
* [gps\_pvt](https://github.com/fenrir-naru/gps_pvt) ⭐ 6 | 🐛 0 | 🌐 C++ | 📅 2026-08-27 - An Open Source Program Package for GNSS Positioning which is runnable and controllable via [Ruby](https://www.ruby-lang.org/). RINEX ver.2/3, SP3, ANTEX, and u-blox UBX parsers are included.
* [Kshana](https://github.com/AshfordeOU/kshana) ⭐ 2 | 🐛 0 | 🌐 Fluent | 📅 2026-12-03 - Open, reproducible PNT-resilience simulator in Rust (with Python and WebAssembly bindings). SGP4/SDP4 orbits, IAU 2006/2000A reference frames, GNSS availability/DOP, GNSS/INS fusion, ARAIM/RAIM integrity, SBAS protection levels, and Allan deviations; SGP4 validated against all 666 AIAA 2006-6753 vectors. Includes RINEX/SP3/CCSDS interop and an in-browser playground at <https://kshana.dev>.
* [simt-gnss](https://github.com/QuazarMedia/simt-gnss) ⭐ 2 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-28 - Kotlin GNSS engine for Android and the JVM that turns raw GNSS measurements into positions: broadcast navigation message decoding, RTCM 3, weighted least squares, TDCP/Doppler Kalman filtering, and RTK with LAMBDA. Used by the native Android app SIMT ([Google Play](https://play.google.com/store/apps/details?id=app.simt)). [How it was built](https://blog.simt.space/posts/how-we-built-an-open-source-gnss-engine-for-android/).
* [nvmt](https://github.com/abduallahmohamed/nvmt) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2027-01-01 - Python tracker that fuses IMU, GNSS, compass and wheel-speed measurements arriving at different rates and with delay, and keeps tracking through GNSS outages.

### Data

* [GPSTest Device Database](https://bit.ly/gpstest-device-database) - A list of device capabilities (e.g., supported GNSS constellations and carrier frequencies) crowd-sourced from users of the [GPSTest Android app](https://github.com/barbeau/gpstest) ⭐ 2,520 | 🐛 109 | 🌐 Kotlin | 📅 2027-01-01.
* [UrbanNav](https://github.com/IPNL-POLYU/UrbanNavDataset) ⭐ 658 | 🐛 3 | 🌐 Python | 📅 2026-10-15 - An Open-Sourcing Localization Dataset Collected in Asian Urban Canyons, including Tokyo and Hong Kong.
* [Android smartphones high accuracy GNSS datasets](https://www.kaggle.com/google/android-smartphones-high-accuracy-datasets) by Google - Datasets collected from multiple Android phones, accompanied with high accuracy ground truth. This dataset has 39 traces collected from Pixel 4, Pixel 4 XL, and Xiaomi Mi8. They contain CN0, carrier phase, Doppler rate, satellite transmit time, signal arrival time, and other raw GNSS measurements of L1, L5 channels from GPS, Galileo, GLONASS, Beidou, and QZSS. Precise location ground truth files collected using NovAtel SPAN system are provided. Part of the [Google Smartphone Decimeter Challenge at ION GNSS+ 2021](https://developer.android.com/guide/topics/sensors/google_open_dataset_challenge.pdf).
* [REseau NAtional GNSS (RÉNAG) permanent](https://renag.resif.fr/en/) - A network of u-blox receivers in France. Archived data is available [here](https://renag.resif.fr/pub/centipede_1s/).

### Social media

* [EUSPA](https://twitter.com/EU4Space) - EU Agency for the Space Programme.
* [GNSS Status](https://twitter.com/GNSS_Status) - GNSS satellites updated status.
* [IGS](https://twitter.com/IGSorg) - International GNSS Service.

### Blogs

* [BlackDotGNSS](https://www.blackdotgnss.com/blog/) - Technical discussions related to GNSS data processing.
* [Kalmix GNSS Handbook](https://www.kalmixtech.com/blogs/blog/tagged/gnss-handbook) - Practical engineering notes on GNSS fundamentals, pseudorange, signal bands, RTCM/NTRIP correction workflows, NMEA 0183, and coordinate systems for RTK integration.
* [rtklibexplorer](https://rtklibexplorer.wordpress.com/) - Using RTKLIB for precise positioning with low-cost GNSS receivers.

### Wikis

* [Navipedia](https://gssc.esa.int/navipedia/index.php/Main_Page) by ESA - An online reference for GNSS systems and data processing.

### Videos

* [*How to get one-meter location-accuracy from Android devices (Google I/O '18)*](https://www.youtube.com/watch?v=vywGgSrGODU) by Google - Discussion of calculating position from raw GNSS measurements, including carrier phase measurements, as well as Wi-Fi RTT.

### Articles

* [*Android - Raw GNSS Measurements*](https://developer.android.com/guide/topics/sensors/gnss) by Google - Lists Android devices that support raw GNSS measurements as well as documentation for [GNSSLogger](https://github.com/google/gps-measurement-tools#gnsslogger) ⭐ 857 | 🐛 6 | 🌐 Java | 📅 2026-12-31 and Google's [GPS Measurement Tools](https://github.com/google/gps-measurement-tools) ⭐ 857 | 🐛 6 | 🌐 Java | 📅 2026-12-31 suite.
* [*GNSS Analysis Tools from Google*](https://insidegnss.com/gnss-analysis-tools-from-google/) by Inside GNSS - Discussion of Google's [GPS Measurement Tools](https://github.com/google/gps-measurement-tools) ⭐ 857 | 🐛 6 | 🌐 Java | 📅 2026-12-31 suite.
* [*Dual-frequency GNSS on Android devices*](https://medium.com/@sjbarbeau/dual-frequency-gnss-on-android-devices-152b8826e1c) by Sean Barbeau - Discussion of dual-frequency GNSS support on Android, including screenshots showing device support for dual-frequency in GPSTest.
* [*tl;dr — Dual-frequency GNSS on Android — Table of devices*](https://medium.com/@sjbarbeau/tl-dr-dual-frequency-gnss-on-android-table-of-devices-9be4bbb83a7b) by Sean Barbeau - Table summarizing the above article.
* [Improving urban GPS accuracy for your app](https://www.gpsworld.com/google-to-improve-urban-gps-accuracy-for-apps/) by Frank van Diggelen and Jennifer Wang at Google - Description of Google's improvements to the fused location provider using 3D mapping aided corrections.
* [*Measuring GNSS Accuracy on Android devices*](https://medium.com/@sjbarbeau/measuring-gnss-accuracy-on-android-devices-6824492a1389) by Sean Barbeau - Discussion of *estimated* and *actual* accuracy on Android, including the feature in GPSTest to measure actual accuracy.
* [*RTK fix ratio under tree canopy and rain: a field review*](https://gnss-solutions.com/rtk-fix-ratio-under-tree-canopy-rain-field-review/) by Eview GNSS - Review of 36 RTKPLOT screenshots from multi-receiver RTK sessions under tree canopy and rain (Septentrio mosaic-X5/mosaic-H), with fix ratios, data limitations and a test design for evaluating receivers under canopy.
* [*SAR and GNSS, monitoring Earth from space*](https://medium.com/worldsensing-techblog/sar-and-gnss-monitoring-earth-from-space-24d12c31b3b) by Toni M. del Hoyo in Worldsensing's Tech Blog - Overview on Global Navigation Satellite systems and on Synthetic Aperture Radar
* [*Using GNSS Raw Measurements on Android Devices*](https://galileognss.eu/wp-content/uploads/2018/05/Using-GNSS-Raw-Measurements-on-Android-devices.pdf) by GSA GNSS Raw Measurements Task Force - Technical discussion of how to determine a device's position based on raw pseudorange measurements provided via Android APIs.

### Peer-reviewed publications

#### Positioning with raw measurements

* Crosta, P., Galluzzo, G., Rodriguez, R.L., Otero, X., Zoccarato, P., De Pasquale, G, & Melara, A. (2019). Galileo Hits the Spot, InsideGNSS, September 29, 2019. <https://insidegnss.com/galileo-hits-the-spot/>
* Everett, T. (2022). "3rd Place Winner: 2022 Smartphone Decimeter Challenge: An RTKLIB Open-Source Based Solution," Proceedings of the 35th International Technical Meeting of the Satellite Division of The Institute of Navigation (ION GNSS+ 2022), Denver, Colorado, September 2022, pp. 2265-2275. <https://doi.org/10.33012/2022.18376>
* Fortunato, M., Ravanelli, M., & Mazzoni, A. (2019). Real-time geophysical applications with Android GNSS raw measurements. Remote Sensing, 11(18), 2113. <https://www.mdpi.com/2072-4292/11/18/2113>
* Gogoi, N., Minetto, A., & Dovis, F. (2019). On the cooperative ranging between android smartphones sharing raw GNSS measurements. In 2019 IEEE 90th Vehicular Technology Conference (VTC2019-Fall) (pp. 1-5). IEEE.
  <https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8891320>
* Gogoi, N., Minetto, A., Linty, N., & Dovis, F. (2018). A controlled-environment quality assessment of android GNSS raw measurements. Electronics, 8(1), 5. <https://www.mdpi.com/2079-9292/8/1/5>
* Håkansson, M. (2019). Characterization of GNSS observations from a Nexus 9 Android tablet. GPS solutions, 23(1), 21. <https://link.springer.com/article/10.1007/s10291-018-0818-7>
* Hu, J.; Yi, D.; Bisnath, S. A Comprehensive Analysis of Smartphone GNSS Range Errors in Realistic Environments. Sensors 2023, 23, 1631. <https://doi.org/10.3390/s23031631>
* Lee, D. K., Nedelkov, F., & Akos, D. M. (2022). Assessment of android network positioning as an alternative source of navigation for drone operations. Drones, 6(2), 35.<https://www.mdpi.com/2504-446X/6/2/35>
* Li, B., Miao, W., Chen, G. et al. (2022). Ambiguity resolution for smartphone GNSS precise positioning: effect factors and performance. J Geod 96, 63. <https://doi.org/10.1007/s00190-022-01652-7>
* Li, G., & Geng, J. (2019). Characteristics of raw multi-GNSS measurement error from Google Android smart devices. GPS Solutions, 23, 1-16. <https://link.springer.com/article/10.1007/s10291-019-0885-4>
* Li, G., & Geng, J. (2022). Android multi-GNSS ambiguity resolution in the case of receiver channel-dependent phase biases. Journal of Geodesy, 96(10), 72. <https://link.springer.com/article/10.1007/s00190-022-01656-3>
* Li, X., Wang, H., Li, X. et al. (2022). PPP rapid ambiguity resolution using Android GNSS raw measurements with a low-cost helical antenna. J Geod 96, 65. <https://doi.org/10.1007/s00190-022-01661-6>
* Liu, W., Shi, X., Zhu, F., Tao, X., & Wang, F. (2019). Quality analysis of multi-GNSS raw observations and a velocity-aided positioning approach based on smartphones. Advances in Space Research, 63(8), 2358-2377. <https://www.sciencedirect.com/science/article/pii/S0273117719300122>
* Marinaro, G. (2019). Improved Positioning techniques for positioning based on raw GNSS measurements from smartphones. Politecnico di Torino, Corso di laurea magistrale in Ict For Smart Societies (Ict Per La Società Del Futuro). <https://webthesis.biblio.polito.it/11702/>
* Ng, H., Zhang, G., Luo, Y., Hsu, L. (2021). Urban positioning: 3D mapping-aided GNSS using dual-frequency pseudorange measurements from smartphones. NAVIGATION. 2021; 68: 727– 749. <https://doi.org/10.1002/navi.448>
* Paziewski, J., Fortunato, M., Mazzoni, A. & Odolinski, R. (2021). An analysis of multi-GNSS observations tracked by recent Android smartphones and smartphone-only relative positioning results, Measurement, Volume 175, 2021, <https://doi.org/10.1016/j.measurement.2021.109162>.
* Riley, S., Landau, H., Gomez, V., Mishukova, N., Lentz, W. & Clare, A. (2018). Positioning with Android: GNSS observables. GPS World. January 17, 2018. <https://www.gpsworld.com/positioning-with-android-gnss-observables/>
* Suzuki, T. (2023). Precise Position Estimation Using Smartphone Raw GNSS Data Based on Two-Step Optimization. Sensors 23.3 (2023): 1205. <https://www.mdpi.com/1424-8220/23/3/1205>
* Siddakatte, R., Broumandan, A., & Lachapelle, G. (2017). Performance evaluation of smartphone GNSS measurements with different antenna configurations. In Proceedings of the international navigation conference. <https://schulich.ucalgary.ca/labs/position-location-and-navigation/files/position-location-and-navigation/siddakatte2017conference_c.pdf>
* Tao, X., Liu, W., Wang, Y., Li, L., Zhu, F., & Zhang, X. (2023). Smartphone RTK positioning with multi-frequency and multi-constellation raw observations: GPS L1/L5, Galileo E1/E5a, BDS B1I/B1C/B2a. Journal of Geodesy, 97(5), 43. <https://link.springer.com/article/10.1007/s00190-023-01731-3>
* Uradziński, Marcin and Bakuła, Mieczysław. "Comparison of L1 and L5 GPS smartphone absolute positioning results" Journal of Applied Geodesy, vol. 18, no. 1, 2024, pp. 51-68. <https://doi.org/10.1515/jag-2023-0039>
* Wang, J., Shi, C., Zheng, F. et al. Multi-frequency smartphone positioning performance evaluation: insights into A-GNSS PPP-B2b services and beyond. Satell Navig 5, 25 (2024). <https://doi.org/10.1186/s43020-024-00146-5>
* Wanninger, L. & Heßelbarth, A. (2020). GNSS code and carrier phase observations of a Huawei P30 smartphone: quality assessment and centimeter-accurate positioning, GPS Solutions, 24:64, March 2020. <https://link.springer.com/content/pdf/10.1007/s10291-020-00978-z.pdf>
* Yong, C.Z., Odolinski, R., Zaminpardaz, S., Moore, M., Rubinov, E., Er, J., Denham, M. (2021). Instantaneous, Dual-Frequency, Multi-GNSS Precise RTK Positioning Using Google Pixel 4 and Samsung Galaxy S20 Smartphones for Zero and Short Baselines. Sensors 2021, 21, 8318. <https://doi.org/10.3390/s21248318>.
* Zangenehnejad, F., & Gao, Y. (2023). Stochastic Modeling of Smartphones GNSS Observations Using LS-VCE and Application to Samsung S20. Sensors, 23(7), 3478. <https://www.mdpi.com/1424-8220/23/7/3478>
* Zangenehnejad, F., Jiang, Y., & Gao, Y. (2023). GNSS Observation Generation from Smartphone Android Location API: Performance of Existing Apps, Issues and Improvement. Sensors, 23(2), 777. <https://www.mdpi.com/1424-8220/23/2/777>

#### Jamming and spoofing

* Ceccato, S., Formaggio, F., Caparra, G., Laurenti, N. & Tomasin, S., "Exploiting side-information for resilient GNSS positioning in mobile phones," 2018 IEEE/ION Position, Location and Navigation Symposium (PLANS), Monterey, CA, USA, 2018, pp. 1515-1524, doi: 10.1109/PLANS.2018.8373546.
* Miralles, D., Levigne, N., Akos, D. M., Blanch, J., & Lo, S. (2018). Android raw GNSS measurements as the new anti-spoofing and anti-jamming solution. In Proceedings of the 31st International Technical Meeting of the Satellite Division of The Institute of Navigation (ION GNSS+ 2018) (pp. 334-344). <https://www.ion.org/publications/abstract.cfm?articleID=15883>
* O'Driscoll, C., Winkel, J., & Hernandez, I. F. (2023). Assisted NMA proof of concept on Android smartphones. In 2023 IEEE/ION Position, Location and Navigation Symposium (PLANS) (pp. 559-569). IEEE.
  <https://ieeexplore.ieee.org/abstract/document/10139953>
* Rustamov, A., Minetto, A., & Dovis, F. (2023). Improving GNSS spoofing awareness in smartphones via statistical processing of raw measurements. IEEE Open Journal of the Communications Society, 4, 873-891.
  <https://ieeexplore.ieee.org/abstract/document/10081330>
* Spens, N., Lee, D. K., Nedelkov, F., & Akos, D. (2022). Detecting GNSS jamming and spoofing on Android devices. NAVIGATION: Journal of the Institute of Navigation, 69(3). <https://navi.ion.org/content/navi/69/3/navi.537.full.pdf>
* Strizic, L., Akos, D. M., & Lo, S. (2018, February). Crowdsourcing GNSS jammer detection and localization. In Proceedings of the 2018 International Technical Meeting of The Institute of Navigation (pp. 626-641). <https://www.ion.org/publications/pdf.cfm?articleID=15546>
* Wang, Z., Li, H., Wen, J., & Lu, M. (2021). Prototype Development of an Online Spoofer Localization System Using Raw GNSS Measurements of Android Smartphones. In Proceedings of the 34th International Technical Meeting of the Satellite Division of The Institute of Navigation (ION GNSS+ 2021) (pp. 1989-1999). <https://www.ion.org/publications/pdf.cfm?articleID=17995>

### Books

* [Global Navigation Satellite Systems - Education Curriculum](http://www.unoosa.org/pdf/icg/2013/Ed_GNSS_eBook.pdf) by United Nations Office for Outer Space Affairs. Good glossary of GNSS terms.
* [GNSS Data Processing books](https://gage.upc.edu/en/learning-materials/library/gnss-books) by UPC/gAGE - Theory and exercises to learn GNSS data processing (e.g., range modelling, navigation equations, Kalman filter).
* [The Field Guide to Non-Visual Motion Tracking](https://abduallahmohamed.com/nvmt/) by Abduallah Mohamed and Christian Claudel - Free PDF with code. Covers GNSS error sources, loosely and tightly coupled GNSS/INS fusion, late measurements and GNSS outages, on real walking and driving data.

### Lists

* [Upcoming satellite launches](https://www.gpsworld.com/resources/upcoming-gnss-satellite-launches/) by GPS World
* Galileo
  * [Supported devices (official)](https://www.usegalileo.eu/EN/inner.html#data=smartphone)
  * [Real-time status (official)](https://www.gsc-europa.eu/system-service-status/constellation-information)
* Positioning Australia
  * [Global Navigation Satellite System Data Centre (official)](https://gnss.ga.gov.au/)
* QZSS
  * [Supported devices (official)](https://qzss.go.jp/en/usage/products/list.html#smartphones-tablet-computers)
* WAAS
  * [Real-time status (official)](https://www.nstb.tc.faa.gov/RT_WaasSatelliteStatus.htm)

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2027-01-01._
