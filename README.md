# oscillations
dr. k terrorizing me pt. 4

eeg caps - players moved cursor using eeg signals
goal: isolate which frequencies controlled the cursor

what actually happens:
cursor slides left -> right t=0-2
target appears at the top or bottom right edge
player thinks up or down to reach target

breakdown of task
- cursor is moving when feedback = 1
- 400ms chunks, 50ms overlap every window (need to figure out how to make those....)
- maybe try like s = 0+i e = 400+i where i= linspace[0,50, length(targetcode)] or smth
- 80point fft
- result : channel x fft bin x trial
- average each fft
- find pearson correlation (which frequencies in which regions were relevant)
- pearson correlation plot (channel x frequency)
- topoplot 0-24hz fft
- colorbars should all be the same
- Laplacian spatial filter to 9 11 13 16 18 20 and compare w/o filter
