Clock Distribution
##################

Clock distribution is as shown in Figure 7.

.. figure:: /images/LimeSDR-XTRX_v1.4_diagrams_clock.png
  :width: 600

  Figure 7. LimeSDR XTRX v1.4 board clock distribution block diagram

The LimeSDR XTRX board features an onboard 26.00 MHz VCTCXO as the reference clock for the LMS7002M RF transceiver and FPGA PLLs.

Rakon E6982LF 26.00 MHz voltage controlled temperature compensated crystal oscillator (VCTCXO) is the clock source for the board. VCTCXO frequency may be tuned using a 16-bit DAC (IC17). Main VCTCXO parameters are listed in Table 7.

.. list-table:: Table 7. Rakon E6982LF VCTCXO main parameters
   :header-rows: 1

   * - Frequency parameter
     - Value
   * - Calibration (25 °C ± 1 °C)
     - ± 1 ppm max
   * - Stability (-40 to 85 °C)
     - ± 0.2 ppm max
   * - Long-term stability (1 year, 3 years)
     - ± 1 ppm max, ± 2 ppm max
   * - Control voltage range
     - 0.5 V – 2.8 V
   * - Frequency tuning
     - ± 3 ppm
   * - Slope
     - +4 ppm/V

Clock buffer IC8 (LMK00101) has two clock inputs. Input CLKin0 is driven by the onboard VCTCXO XO1 clock (CLK_XO), and input CLKin1 by an external clock (CLK_IN) from MHF4 connector X7 (CLK_IN_EXT) or the mPCIe connector X10 (PCIE_CLK_IN). The input is selected by the FPGA output EXT_CLK, connected to the clock buffer SEL0 pin: low selects CLK_XO (default, internal pull-down), high selects CLK_IN.

The clock buffer distributes the reference clock to the RF transceiver and the FPGA. Buffered clock output LMK_CLKOUT1 is available on the mPCIe connector (X10) pin 30 via analogue switch IC20, and LMK_CLKOUT4 on the dedicated MHF4 connector X14.

The board clock lines and other related signals/information are listed in Table 8.

.. list-table:: Table 8. LimeSDR XTRX main clock lines
   :header-rows: 1

   * - Schematic signal name
     - Source
     - Destination
     - I/O standard
   * - CLK_XO
     - (VC)TCXO (XO1)
     - Clock buffer (IC8)
     - Clipped sinewave
   * - CLK_IN
     - CLK_IN_EXT or PCIE_CLK_IN
     - Clock buffer (IC8)
     - 3.3 V
   * - CLK_IN_EXT
     - MHF4 connector (X7)
     - CLK_IN
     - 3.3 V
   * - PCIE_CLK_IN
     - mPCIe connector (X10)
     - CLK_IN
     - 3.3 V
   * - LMS_TxPLL_CLK
     - Clock buffer (IC8)
     - RF transceiver
     - 1.8 V
   * - LMS_RxPLL_CLK
     - Clock buffer (IC8)
     - RF transceiver
     - 1.8 V
   * - FPGA_CLK
     - Clock buffer (IC8)
     - FPGA
     - 3.3 V
   * - LMK_CLKOUT1
     - Clock buffer (IC8)
     - mPCIe connector (X10) via IC20
     - 3.3 V
   * - LMK_CLKOUT4
     - Clock buffer (IC8)
     - MHF4 connector (X14)
     - 3.3 V
   * - LMS_MCLK1
     - RF transceiver
     - FPGA
     - 3.3 V
   * - LMS_FCLK1
     - FPGA
     - RF transceiver
     - 3.3 V
   * - LMS_MCLK2
     - RF transceiver
     - FPGA
     - 3.3 V
   * - LMS_FCLK2
     - FPGA
     - RF transceiver
     - 3.3 V
   * - PCIE_REF_CLK_P/N
     - PCIe
     - FPGA
     - Differential (HCSL)
   * - 1PPSO_GPIO2(1P)
     - FPGA
     - mPCIe
     - 3.3 V
   * - 1PPSI_GPIO1(1N)
     - External
     - FPGA
     - 3.3 V
   * - 1PPS_IN
     - MHF4 connector (X6)
     - FPGA
     - 3.3 V
   * - GNSS_1PPS
     - GNSS
     - FPGA
     - 3.3 V