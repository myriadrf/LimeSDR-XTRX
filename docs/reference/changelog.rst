Changelog
#########

The first production LimeSDR XTRX was revision v1.2, and so this changelog starts with changes from that point.

.. note::
   Details of internal-only versions which were never released are not included here.

v1.4
****

The reference clock structure was simplified: the separate analogue switch for reference clock source selection was removed, and the clock buffer was replaced with one that has two selectable inputs. A dedicated clock output connector was added.

The USB transceiver was replaced due to end of life, and the GNSS receiver power supply was changed to reduce spurs in the transmitted signal.

Various other small changes. See below for details.

RF Transceiver
==============

LMS7002M test outputs LMS_TSTAO, LMS_TSTDO0 and LMS_TSTDO1 can now be connected to 1PPS input connector X6 via 0 |Omega| resistors R52, R54 and R55 (not fitted by default) for test signal measurement.

.. figure:: /images/LimeSDR-XTRX_v1.4_LMS_test_changes.png
  :width: 400

  Figure 1. LMS7002M test outputs

The 1PPS input connector X6 was changed from U.FL to the smaller MHF4 connector, and ESD protection (ESD8) was added.

.. figure:: /images/LimeSDR-XTRX_v1.4_X6_changes.png
  :width: 300

  Figure 2. X6 MHF4 connector

The LMS7002M VDD_TBB supply (pin P4) was changed from VCC1P25_LMS to VCC1P4_LMS. This increases the TBB gain saturation level by 1–2 dB.

.. figure:: /images/LimeSDR-XTRX_v1.4_LMS_power_changes.png
  :width: 600

  Figure 3. LMS7002M power changes

Clock
=====

Clock block diagram updated.

.. figure:: /images/LimeSDR-XTRX_v1.4_diagrams_clock.png
  :width: 600

  Figure 4. Clock block diagram

The 74LVC1G3157FZ4 analogue switch (IC15), used to select between CLK_XO and CLK_IN, was removed. The LMK00105 clock buffer (IC8) was replaced with LMK00101, which has two inputs, so no external switch is needed. The clock source selection logic is unchanged (EXT_CLK low selects CLK_XO, high selects CLK_IN).

A dedicated MHF4 clock output connector (X14) was added, connected to LMK_CLKOUT4. Reference clock connector X7 was changed from U.FL to MHF4 and is now an external clock input only (CLK_IN_EXT); the optional clock output function was removed.

.. figure:: /images/LimeSDR-XTRX_v1.4_clock_changes.png
  :width: 600

  Figure 5. Clock buffer and connector changes

The clock signal to the mPCIe connector (via analogue switch IC20) was renamed from LMK_CLKOUT4 to LMK_CLKOUT1.

.. figure:: /images/LimeSDR-XTRX_v1.4_mPCIe_changes.png
  :width: 500

  Figure 6. LMK_CLKOUT1 to mPCIe connector

Miscellaneous
=============

The USB3333E-GL USB transceiver (IC19) was replaced with USB3317C-GJ-TR due to end of life.

.. figure:: /images/LimeSDR-XTRX_v1.4_USB_changes.png
  :width: 600

  Figure 7. USB transceiver

The GNSS receiver (IC11) power rail was changed from VCC3P3_CLK to VCC3P3 to minimise GNSS module spurs in the RF TX signal.

.. figure:: /images/LimeSDR-XTRX_v1.4_GNSS_changes.png
  :width: 500

  Figure 8. GNSS receiver power

The voltage rating of all 0201 100 nF capacitors was corrected in the schematic from 6.3 V to 10 V (documentation change only).

Hardware and BOM Versions
=========================

The hardware version (HW_VER) was increased from 3 to 4. The bill of materials version (BOM_VER) is 0.

.. figure:: /images/LimeSDR-XTRX_v1.4_HW_VER_changes.png
  :width: 300

  Figure 9. HW_VER change

v1.3
****

The reference clock structure was changed, replacing the separate general-purpose buffers with one dedicated clock buffer.

Added the ability to provide an external 3.3 V supply, bypassing the switching regulators.

Various other small changes. See below for details.

RF Transceiver
==============

A single clock signal (LMS_TX_CLK) for both TX and RX PLLs was replaced by two separate clock signals, LMS_TxPLL_CLK for the TX PLL and LMS_RxPLL_CLK for the RX PLL.

.. figure:: /images/LimeSDR-XTRX_v1.3_RF_changes.png
  :width: 300

  Figure 10. Separate LMS7002M RX and TX PLL clock schematics

Clock
=====

Clock buffer updated and XO DAC changed.

.. figure:: /images/LimeSDR-XTRX_v1.3_diagrams_clock.png
  :width: 600

  Figure 11. Clock block diagram

The new clock buffer is LMK00105. It generates clock signals in 1.8 V and 3.3 V logic. LMK00105 schematics are given in Figure 12.

.. figure:: /images/LimeSDR-XTRX_v1.3_buff_changes.png
  :width: 600

  Figure 12. LMK00105 clock buffer schematics

Changed XO DAC from AD5693RACPZ-1RL7 (A grade, INL ±8 LSB, internal reference, VLOGIC) to AD5693BCPZ-RL7 (B grade, INL ±3 LSB, no internal reference, LDAC). Also removed R69 and populated R68 to tie LDAC pin low, so that the DAC updates when new data is written to the input register. XO DAC schematic changes are shown in Figure 13.

.. figure:: /images/LimeSDR-XTRX_v1.3_dac_changes.png
  :width: 600

  Figure 13. XO DAC changes

Power
=====

It is now possible to connect VCC_EXT directly to VCC3P3 and VCC_CLK accordingly.

.. figure:: /images/LimeSDR-XTRX_v1.3_diagrams_power.png
  :width: 600

  Figure 14. Power distribution block diagram

The 3.3 V power signals generated by the switching regulators were renamed from VCC3P3 to VCC3P3_SW and from VCC_CLK to VCC_CLK_SW, and can now be disconnected from the main VCC3P3 and VCC_CLK power signals by removing R201 and R202.

Also removed the VCC1P8_CLK power net and inductor. All switching regulator schematic changes are shown below.

.. figure:: /images/LimeSDR-XTRX_v1.3_swreg_changes.png
  :width: 600

  Figure 15. Switching regulator changes

Added power rail source selection for VCC3P3 and VCC_CLK. By default, the switching regulator outputs are selected as the source (R201, R202 are populated and R198, R199 are removed) as shown in Figure 16.

.. figure:: /images/LimeSDR-XTRX_v1.3_powsel_changes.png
  :width: 600

  Figure 16. Power source selection


Miscellaneous
=============

To make schematic signal naming more consistent, the PCIE_CLK_IN signal name was added to the mPCIe connector (X10) pin 19. Also CLK_OUT signal name was changed to LMK_CLKOUT4, due to changes in the clock network described above.

The PCIE_PERST# signal pull-down resistor (R90) was removed from the schematics, and series resistor R89 was changed from 47k to 0R.

.. figure:: /images/LimeSDR-XTRX_v1.3_mPCIe_changes.png
  :width: 600

  Figure 17. mPCIe connector changes

To make the schematics easier to read, the mechanical components shown below were moved from the 05_LMS7002M_Misc sheet to the 09_Misc sheet.

.. figure:: /images/LimeSDR-XTRX_v1.3_Mech_changes.png
  :width: 600

  Figure 18. Mechanical components

Hardware and BOM Versions
=========================

The hardware version (HW_VER) was increased from 2 to 3, to allow software to automatically ascertain the board version. The bill of materials version (BOM_VER) is 0 (R49 populated), indicating the original LimeSDR XTRX v1.3 build.

New BOM_VER and HW_VER schematics are given in Figure 19.

.. figure:: /images/LimeSDR-XTRX_v1.3_BOM_changes.png
  :width: 600

  Figure 19. FPGA BOM_VER and HW_VER schematic changes

v1.2
****

First production version.