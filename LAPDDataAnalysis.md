- Probably need to apply cut on rising time (T80 - T20). Sometimes this is very large (typically > 30-40) and this seems to be when we have pile up pulses. Thus applying such a cut would remove (at least partly) pile up pulses.

- Probably need to apply cut on pulse width (Tf20 - T20). Sometimes this is negative, indicating a pile-up pulse with, in all observed cases, Tf20 = 0.
One cut could be Tf20 != 0. Investigate more to see if some other cut is needed.

- Probably need to remove pulse that saturate (Sat == 0) because they produce rather smeared peak at high energies due to combined effect of response differences between channels and different pedestals