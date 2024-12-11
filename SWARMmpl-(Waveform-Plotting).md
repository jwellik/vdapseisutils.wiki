SWARMmpl is a package designed to make [SWARM](https://volcanoes.usgs.gov/software/swarm/index.shtml)-like plots in matplotlib. Plot helicorders, spectrograms, or waveforms.

## Helicorder
SwarmMPL (vdapseisutils.core.swarmmpl) provides MatPlotLib based codes for plotting helicorders and "clipboards" (waveforms, spectrograms, or both). The Helicorder plotting routines borrow heavily from the 'dayplot' mode available to ObsPy Stream objects. SwarmMPL's Helicorder is more flexible. Look at [Helicorder_Goma_earthquakes.py](https://github.com/jwellik/vdapseisutils/blob/main/gallery/Helicorder_Goma_earthquakes.py) for examples of the flexible usage.
```
>>> from vdapseisutils.gallery import Helicorder_Goma_earthquakes
>>> Helicorder_Goma_earthquakes.main()
```
<img src="https://github.com/jwellik/vdapseisutils/blob/main/gallery/output/Helicorder_Goma_earthquakes.png" width=600 alt="Helicorder" />