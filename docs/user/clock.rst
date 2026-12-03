Reference Clock
###############

The LimeSDR XTRX clock system is based on a high-stability 26 MHz VCTCXO (Voltage Controlled Temperature Compensated Crystal Oscillator) which can be tuned via an external 1PPS reference signal or GPSDO function. 

The board provides reference clock and 1PPS input and output via the Mini PCIe connector, as well as dedicated coaxial connectors for reference clock input (X7) and 1PPS input (X6).

.. note:: 
   On v1.4 boards, X6 and X7 are MHF4 connectors, and a dedicated MHF4 clock output connector (X14) is provided.

   On v1.2 and v1.3 boards, X6 and X7 are U.FL connectors, and X7 can optionally be used as a clock output. 

.. list-table:: Table 3. Clock Functions
   :header-rows: 1
   :stub-columns: 1

   * - Function
     - Specification
     - Notes
   * - Onboard Oscillator
     - 26 MHz VCTCXO
     - Rakon E6982LF, ±0.2 ppm stability
   * - External Clock Input
     - mPCIe pin 19 or X7
     - 10–52 MHz, 1.8 V to 3.3 V
   * - Clock Output
     - mPCIe pin 30, X14 (v1.4) or X7 (v1.2, v1.3, optional)
     - 3.3 V CMOS
   * - 1PPS Input
     - mPCIe pin 3 or X6
     - 3.3 V CMOS
   * - 1PPS Output
     - mPCIe pin 5
     - 3.3 V CMOS

.. note::
   By default, U.FL connector X7 is an external clock input. To use it as a clock output, remove R57 and fit R56 (0 |Omega|) on v1.2 boards, or remove R155 and fit R156 (0 |Omega|) on v1.3 boards. On v1.4 boards, X7 is an input only; use connector X14 for clock output.

.. warning::
   When using external clock references, ensure signal levels and frequencies match specifications. 
   
   Improper clock signals may cause unstable operation and potential damage to the device.

