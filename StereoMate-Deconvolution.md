The StereoMate Deconvolution plugin uses the [Parallel Iterative Deconvolution](https://github.com/stevenjwest/iterativedeconv) algorithm written by Piotr Wendykier, based on an earlier non-parallel implementation called [Iterative Deconvolution 3D](https://www.optinav.info/Iterative-Deconvolve-3D.htm) by Peter Dougherty at Opti Nav.


## Built-in Point Spread Functions

This plugin also contains pre-formed theoretical Point Spread Functions (PSFs) for the confocal microscope.  Currently, only excitation PSFs for the oil-immersion 1.4NA objective exist, with the following properties:

* Excitation Wavelengths:  405nm, 488nm, 546nm, 647nm

* XY spacing: 0.04um (40nm), 0.06um (60nm)

* Z spacing: 0.1um (100nm)

* Pinhole: 1AU

* Immersion, coverglass, mountant RI:  1.518


[[images/01_SM_DEC_screenshots/00_PSF.png]]

_FIGURE 1: Example of built-in PSF from StereoMate Deconvolution plugin.  This shows the 488nm excitation PSF in two views: the Z slice with the maximum pixel value (XY) and the Y slice with the maximum pixel value (XZ).  The data has been pseudo-coloured with the displayed look-up table to make the PSFs full structure visible._

The PSFs were built with [PSF Lab](https://www.onemolecule.com), which provide realistic theoretical PSFs for the confocal microscope.  Theoretical PSFs are advantageous in that they provide robust and noise-free data at regions of the PSF where the signal is very low, which is important for accurate deconvolution.  It is extremely difficult to build reliable and low-noise experimental PSFs by imaging small fluorescent beads (mainly because smaller beads are very dim, hard to image, bleach easily, and then many beads need to be aligned and averaged to form a PSF), and so it is recommended to utilise the convenience of these pre-made built-in PSFs.  However, the PSFs only model the excitation wavelength, and therefore will never fully reconstruct a fluorescent signal - and this fact is likely to cause more error than any slight mis-match in certain acquisition settings (wavelength, NA, light path RI).

The confocal image stacks must be appropriately sampled for deconvolution to work.  The Nyquist Rate for 405nm excitation is 40x40x100nm XYZ resolution, and for four-colour imaging (405nm 488nm 546nm 647nm excitation) this resolution must be used.  Some argue that the [Nyquist Rate can be eased for confocal microscopy](https://svi.nl/NyquistRate#Confocal_case), and for this purpose the PSFs are also presented at 60x60x100nm XYZ resolution.  It is important to always use the same resolution in the confocal image stack as the PSF used for deconvolution.

As deconvolution requires high resolution, and almost every confocal microscope comes with an oil-immersion 1.4NA objective lens, PSFs have only been made for this highly resolving objective.  Where possible use the 1.4NA oil-immersion objective, although if a 1.45NA oil-immersion is all that is available, the PSFs will likely be extremely similar to the ones provided in the StereoMate Deconvolution plugin.

Note that the objective MUST be oil-immersion, as the light path configured for building the PSF used a consistent refractive index of 1.518 (through immersion medium, coverglass, and mountant/tissue).  It is further recommended that tissue be dehydrated and mounted in an organic mounting medium (DPX, or BABB), as this will more closely match this refractive index.  If an organic mountant is employed, cover glass thinner than the standard 170um (Number 1.5) can be used.  Please contact me with any questions about this.

If the excitation wavelength is not perfectly aligned with the ones listed here (405nm, 488nm, 546nm, 647nm), then choose the closest wavelength.  For example the 546nm PSF will work for 555nm excitation.

The key message here is that the deconvolution will not be perfect, but it will significantly improve signal to noise in appropriately sampled images (at the Nyquist Rate), even if the RI, wavelength, or NA are slightly out.


## Setup: