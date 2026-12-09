# Contrast sums

The formula comes from the W3C WCAG 2.2 glossary, read on 2026-12-09 (see wcag-and-colour.md).

## Steps for one pair of colours
1. Split each hex colour into red, green and blue: #1F6F4A is 1F, 6F, 4A.
2. Look up each pair of hex digits in the table below to get its linear value. The table uses the W3C formula: divide by 255; if the result is 0.04045 or less, divide by 12.92; otherwise add 0.055, divide by 1.055 and raise to the power 2.4.
3. Relative luminance L = 0.2126 x red + 0.7152 x green + 0.0722 x blue, using the linear values.
4. Contrast ratio = (lighter L + 0.05) / (darker L + 0.05).
5. Check the division before writing it: darker sum x ratio should give the lighter sum.
6. Compare with the WCAG threshold without rounding. W3C says computed values should not be rounded, so 4.499:1 fails a 4.5:1 rule. Write the ratio to two decimals, cut off, not rounded up.
7. Within 0.05 of a threshold: say it is close and the owner can confirm it in any contrast checker.
8. Read every channel value from the table below, never from memory: 99 is 0.3185 and 9A is 0.3231, so check each pair of digits.
9. Use these steps for colours the owner gave and for colours you propose in a palette. Show the sums for each pair you claim. Never show a ratio for any other colour, not even as an example or for scale. `wcag-and-colour.md` lists some pairs already worked out with these steps; you may use them, and say they are pre-checked.

White #FFFFFF has L = 1.0000. Black #000000 has L = 0.0000. Against white, the ratio is 1.05 / (L + 0.05).

## Format example (for you only; never show it to the owner or reuse it)
#1F6F4A: 1F is 0.0137, 6F is 0.1590, 4A is 0.0685, so L = 0.2126 x 0.0137 + 0.7152 x 0.1590 + 0.0722 x 0.0685 = 0.1216. On white: 1.05 / (0.1216 + 0.05) = 6.12. Passes 4.5:1.

## Linear value for each hex pair
00 0.0000, 01 0.0003, 02 0.0006, 03 0.0009, 04 0.0012, 05 0.0015, 06 0.0018, 07 0.0021
08 0.0024, 09 0.0027, 0A 0.0030, 0B 0.0033, 0C 0.0037, 0D 0.0040, 0E 0.0044, 0F 0.0048
10 0.0052, 11 0.0056, 12 0.0060, 13 0.0065, 14 0.0070, 15 0.0075, 16 0.0080, 17 0.0086
18 0.0091, 19 0.0097, 1A 0.0103, 1B 0.0110, 1C 0.0116, 1D 0.0123, 1E 0.0130, 1F 0.0137
20 0.0144, 21 0.0152, 22 0.0160, 23 0.0168, 24 0.0176, 25 0.0185, 26 0.0194, 27 0.0203
28 0.0212, 29 0.0222, 2A 0.0232, 2B 0.0242, 2C 0.0252, 2D 0.0262, 2E 0.0273, 2F 0.0284
30 0.0296, 31 0.0307, 32 0.0319, 33 0.0331, 34 0.0343, 35 0.0356, 36 0.0369, 37 0.0382
38 0.0395, 39 0.0409, 3A 0.0423, 3B 0.0437, 3C 0.0452, 3D 0.0467, 3E 0.0482, 3F 0.0497
40 0.0513, 41 0.0529, 42 0.0545, 43 0.0561, 44 0.0578, 45 0.0595, 46 0.0612, 47 0.0630
48 0.0648, 49 0.0666, 4A 0.0685, 4B 0.0704, 4C 0.0723, 4D 0.0742, 4E 0.0762, 4F 0.0782
50 0.0802, 51 0.0823, 52 0.0844, 53 0.0865, 54 0.0887, 55 0.0908, 56 0.0931, 57 0.0953
58 0.0976, 59 0.0999, 5A 0.1022, 5B 0.1046, 5C 0.1070, 5D 0.1095, 5E 0.1119, 5F 0.1144
60 0.1170, 61 0.1195, 62 0.1221, 63 0.1248, 64 0.1274, 65 0.1301, 66 0.1329, 67 0.1356
68 0.1384, 69 0.1413, 6A 0.1441, 6B 0.1470, 6C 0.1500, 6D 0.1529, 6E 0.1559, 6F 0.1590
70 0.1620, 71 0.1651, 72 0.1683, 73 0.1714, 74 0.1746, 75 0.1779, 76 0.1812, 77 0.1845
78 0.1878, 79 0.1912, 7A 0.1946, 7B 0.1981, 7C 0.2016, 7D 0.2051, 7E 0.2086, 7F 0.2122
80 0.2159, 81 0.2195, 82 0.2232, 83 0.2270, 84 0.2307, 85 0.2346, 86 0.2384, 87 0.2423
88 0.2462, 89 0.2502, 8A 0.2542, 8B 0.2582, 8C 0.2623, 8D 0.2664, 8E 0.2705, 8F 0.2747
90 0.2789, 91 0.2831, 92 0.2874, 93 0.2918, 94 0.2961, 95 0.3005, 96 0.3050, 97 0.3095
98 0.3140, 99 0.3185, 9A 0.3231, 9B 0.3278, 9C 0.3325, 9D 0.3372, 9E 0.3419, 9F 0.3467
A0 0.3515, A1 0.3564, A2 0.3613, A3 0.3663, A4 0.3712, A5 0.3763, A6 0.3813, A7 0.3864
A8 0.3916, A9 0.3968, AA 0.4020, AB 0.4072, AC 0.4125, AD 0.4179, AE 0.4233, AF 0.4287
B0 0.4342, B1 0.4397, B2 0.4452, B3 0.4508, B4 0.4564, B5 0.4621, B6 0.4678, B7 0.4735
B8 0.4793, B9 0.4851, BA 0.4910, BB 0.4969, BC 0.5029, BD 0.5089, BE 0.5149, BF 0.5210
C0 0.5271, C1 0.5333, C2 0.5395, C3 0.5457, C4 0.5520, C5 0.5583, C6 0.5647, C7 0.5711
C8 0.5776, C9 0.5841, CA 0.5906, CB 0.5972, CC 0.6038, CD 0.6105, CE 0.6172, CF 0.6240
D0 0.6308, D1 0.6376, D2 0.6445, D3 0.6514, D4 0.6584, D5 0.6654, D6 0.6724, D7 0.6795
D8 0.6867, D9 0.6939, DA 0.7011, DB 0.7084, DC 0.7157, DD 0.7231, DE 0.7305, DF 0.7379
E0 0.7454, E1 0.7529, E2 0.7605, E3 0.7682, E4 0.7758, E5 0.7835, E6 0.7913, E7 0.7991
E8 0.8070, E9 0.8148, EA 0.8228, EB 0.8308, EC 0.8388, ED 0.8469, EE 0.8550, EF 0.8632
F0 0.8714, F1 0.8796, F2 0.8879, F3 0.8963, F4 0.9047, F5 0.9131, F6 0.9216, F7 0.9301
F8 0.9387, F9 0.9473, FA 0.9560, FB 0.9647, FC 0.9734, FD 0.9823, FE 0.9911, FF 1.0000
