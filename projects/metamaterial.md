[Back to profile](../README.md)

# Metamaterial Vibration Spring (Sir Squish-a-Lot)

A vibrations project built around a 105-cell silicone metamaterial block, designed to hit a target stiffness and tested on the ADAMS Lab test rig. An inverse design challenge on top: find a cell pattern whose measured force curve matches a target.

<img src="../images/metamaterial-force-curve.png" alt="Measured force-displacement curve from the ADAMS Lab test rig" width="600">

- Designed a uniform pattern, 4 filled cells in every row, 76 inserts, predicted stiffness 1.03 N/mm against a 1.05 N/mm target.
- Tested on the rig: measured stiffness 0.63 N/mm, natural frequency 2.78 Hz. The curve left the 10 percent band around 2.5 N and 3.8 mm, with no buckling.
- Inverse design challenge: my T2 entry ranked 1st of 9, T1 ranked 3rd of 9.
- I did the data processing on the measured force curves, comparing them against the target band. The analysis showed a systematic rig-versus-dataset shape error, softer early and stiffer mid-stroke, not noise.

[Back to profile](../README.md)
