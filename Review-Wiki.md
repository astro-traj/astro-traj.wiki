Welcome to the astro-traj review wiki!

- [Introduction](#introduction)
- [Technique](#technique)
  - [Sampling](#sampling)
    - [Component and Secondary Mass](#component-star-mass-and-mass-of-the-neutron-star)
    - [Distance](#distance)
    - [Pre Supernova Semi Major Axis](#pre-supernova-semi-major-axis)
    - [Pre Supernova eccentricity](#pre-supernova-eccentricity)
    - [Initialize Off Set From Center](#initialize-off-set-from-center)
    - [Mass of Helium Star](#mass-of-pre-supernova-helium-star)
    - [Supernova Kick Velocity](#supernova-kick-velocity)

  - [Supernova](#supernova)
  - [Checking Supernova Flags](#checking-supernova-flags)
  - [Evolving System](#evolving-system)
  - [Checking Offset](#checking-offset)

# Introduction
The progenitor code executes the following logic. Initialize a galaxy with the certain properties
```
gal=Hernquist_NFW(Galaxy['Mspiral'], Galaxy['Mbulge'], Galaxy['Mhalo'], Galaxy['R_eff'], h, rcut=100)
    samp=Sample(gal)
```
Sampling over a large set of initial conditions (Mass of pre supernova helium star, the kick velocity of the  supernova, etc) and evolve the system in order to see if it  results in a merger and the appropriate off-set from the center of the galaxy within some reasonable time (<14 Giga years)

# Technique
## Sampling
First sampling over a number of parameters is done. Those parameters is the component mass and mass of the neutron star, the mass of the pre supernova helium star the mass of the galaxy the distance The section of the code that is reviewed in this section is as follows:

```python
    dEfrac = 0.0

    # Initialize random draws for some parameters based on number of trials
    print "\nSampling binary parameters..."
    
    Mcomp_dist, Mns_dist = samp.sample_masses(samples, method=args.Ms, size=Nsys)
    # (Msun)

    d_dist = samp.sample_distance(samples, method=args.distance, size=Nsys)
    # (Mpc)

    Apre_dist = samp.sample_Apre(Amin=0.1, Amax=10.0, method=args.Apre, size=Nsys)
    # (Rsun)

    epre_dist = samp.sample_epre(method=args.epre, size=Nsys)
    # (dimensionless)

    PDFR = samp.initialize_R()

    R_dist = samp.sample_R(PDFR, Nsys)
    # (kpc)
    
    PDFMhe = samp.initialize_Mhe(0.6)
    ECSPDFMhe = samp.initialize_Mhe(0.1)
    CCSPDFMhe = samp.initialize_Mhe(1.0)

    Mhe_dist = samp.sample_Mhe(Mmin=Mns_dist, method=args.Mhe, size=Nsys,PDF=PDFMhe,ECSPDF=ECSPDFMhe,CCSPDF=CCSPDFMhe)
    # (Msun)
    ECS,CCS = samp.initialize_Vkick()

    Vkick_dist = samp.sample_Vkick(method=args.Vkick, size=Nsys,ECSPDF=ECS,CCSPDF=CCS,Mhe=Mhe_dist)
# (km/s)
```

### Component Star Mass and Mass of the Neutron Star

[Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.sample_masses)
The available methods for sampling are 'gaussian', 'mean', 'median', or 'posterior'
    Mcomp_dist, Mns_dist = samp.sample_masses(samples, method=args.Ms, size=Nsys)
    # (Msun)

### Distance
[Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.sample_distance)
    d_dist = samp.sample_distance(samples, method=args.distance, size=Nsys)
    # (Mpc)

### Pre Supernova Semi Major Axis
[Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.sample_Apre)
    Apre_dist = samp.sample_Apre(Amin=0.1, Amax=10.0, method=args.Apre, size=Nsys)
    # (Rsun)

### Pre Supernova eccentricity
[Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.sample_epre)
    epre_dist = samp.sample_epre(method=args.epre, size=Nsys)
    # (dimensionless)

### Initialize Off Set From Center
[Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.initialize_R)

    PDFR = samp.initialize_R()

which calls a modified version of the Hernquist PDF: [Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Hernquist_pdf)

[Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.sample_R)
    R_dist = samp.sample_R(PDFR, Nsys)
    # (kpc)

### Mass of Pre Supernova Helium Star
[Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.initialize_Mhe)
    PDFMhe = samp.initialize_Mhe(0.6)
    ECSPDFMhe = samp.initialize_Mhe(0.1)
    CCSPDFMhe = samp.initialize_Mhe(1.0)

[Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.sample_Mhe)
    Mhe_dist = samp.sample_Mhe(Mmin=Mns_dist, method=args.Mhe, size=Nsys,PDF=PDFMhe,ECSPDF=ECSPDFMhe,CCSPDF=CCSPDFMhe)
    # (Msun)
    ECS,CCS = samp.initialize_Vkick()

### Supernova Kick Velocity
[Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.sample_Vkick)
    Vkick_dist = samp.sample_Vkick(method=args.Vkick, size=Nsys,ECSPDF=ECS,CCSPDF=CCS,Mhe=Mhe_dist)

## Supernova
## Checking Supernova Flags
## Evolving System
## Checking Offset