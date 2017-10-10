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
    - [System Resulting from Supernova of Helium Star](#system-resulting-from-supernova-of-helium-star)
    - [Checking Supernova Flags](#checking-supernova-flags)
  - [Evolving System](#evolving-system)
    - [Time to Merger Peters 1964](#time-to-merger-peters-1964)
    - [Distance of Binary From Center](#distance-of-binary-from-center)
  - [Checking Offset](#checking-offset)
- [System Flag](#system-flag)

# Introduction

The progenitor code executes the following logic. First, Initialize a galaxy with the certain properties. Currently, the galaxy model implemented is Hernquist [Code Documentation](https://astro-traj.github.io/api/astro_traj.galaxy.html#astro_traj.galaxy.Hernquist_NFW)

```python
gal=Hernquist_NFW(Galaxy['Mspiral'], Galaxy['Mbulge'], Galaxy['Mhalo'], Galaxy['R_eff'], h, rcut=100)
samp=Sample(gal)
```

Sampling over a large set of initial conditions (Mass of pre supernova helium star, the kick velocity of the  supernova, pre supernova semi major axis, initial distance from center of galaxy), create a binary system and evolve the system in order to see if it results in a.) a merger within some reasonable time (<14 Giga years) and b.) the appropriate off-set from the center of the galaxy. In the following sections, we dive into the code used to accomplish this.

# Technique
## Sampling
First sampling over a number of parameters is done. Those parameters is the component mass and mass of the neutron star, the mass of the pre supernova helium star the mass of the galaxy the distance The section of the code that is reviewed in this section is as follows:

```python
    Nsys=args.trials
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
    dumrand = np.random.uniform(0,1,size=Nsys)
    Mhe_dist = samp.sample_Mhe(Mmin=Mns_dist, method=args.Mhe, size=Nsys, PDF=PDFMhe, ECSPDF=ECSPDFMhe, CCSPDF=CCSPDFMhe, irand=dumrand)
    # (Msun)
    ECS,CCS = samp.initialize_Vkick()

    Vkick_dist = samp.sample_Vkick(method=args.Vkick, size=Nsys, ECSPDF=ECS, CCSPDF=CCS, Mhe=Mhe_dist, irand=dumrand)
```

### Component Star Mass and Mass of the Neutron Star

[Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.sample_masses)
The available methods for sampling are 'gaussian', 'mean', 'median', or 'posterior'

```python
Mcomp_dist, Mns_dist = samp.sample_masses(samples, method=args.Ms, size=Nsys)
# (Msun)
```
The posterior method is used by default. This simply means that we draw samples directly from
Gravitational Wave parameter estimation pdf of the source frame masses of the post supernova binary system

```python
m1 = samples['m1_source'][np.random.randint(0,len(samples['m1_source']),size)]
m2 = samples['m2_source'][np.random.randint(0,len(samples['m2_source']),size)]
```

### Distance
[Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.sample_distance)

```python
    d_dist = samp.sample_distance(samples, method=args.distance, size=Nsys)
    # (Mpc)
```

The default method is median (i.e. the median value from the Gravitational Wave parameter estimation pdf of distance.

```python
d = np.ones(size)*np.median(samples['distance'])
```

### Pre Supernova Semi Major Axis
[Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.sample_Apre)

```python
Apre_dist = samp.sample_Apre(Amin=0.1, Amax=10.0, method=args.Apre, size=Nsys)
# (Rsun)
```

### Pre Supernova eccentricity
The pre supernova eccentricity is assumed to be zero. [Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.sample_epre)

```python
epre_dist = samp.sample_epre(method=args.epre, size=Nsys)
# (dimensionless)
```

### Initialize Off Set From Center

First we initialize [Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.initialize_R) a custom created [Hernquist PDF](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.sample_R) we can sample from

```python
PDFR = samp.initialize_R()
```

We then sample from this distribution

```python
R_dist = samp.sample_R(PDFR, Nsys)
# (kpc)
```

### Mass of Pre Supernova Helium Star

Utilizing equation and results from [Beniamini](https://arxiv.org/pdf/1510.03111.pdf#equation.4.7)
[Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.initialize_Mhe)

```python
    PDFMhe = samp.initialize_Mhe(0.6)
    ECSPDFMhe = samp.initialize_Mhe(0.1)
    CCSPDFMhe = samp.initialize_Mhe(1.0)
```

[Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.sample_Mhe)
```python
    Mhe_dist = samp.sample_Mhe(Mmin=Mns_dist, method=args.Mhe, size=Nsys, PDF=PDFMhe, ECSPDF=ECSPDFMhe, CCSPDF=CCSPDFMhe, irand=dumrand)
    # (Msun)
```

### Supernova Kick Velocity

Initialize:

[Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.initialize_Vkick)

```python
ECS,CCS = samp.initialize_Vkick()
```

[Code Documentation](https://astro-traj.github.io/api/astro_traj.sample.html#astro_traj.sample.Sample.sample_Vkick)

```python
    Vkick_dist = samp.sample_Vkick(method=args.Vkick, size=Nsys, ECSPDF=ECS, CCSPDF=CCS, Mhe=Mhe_dist, irand=dumrand)
```

## Supernova

### System Resulting from Supernova of Helium Star

[Code Documentation](https://astro-traj.github.io/api/astro_traj.system.html#astro_traj.system.System.SN)
We utilize [Kalogera 1996](http://iopscience.iop.org/article/10.1086/177974/meta) From the documentation,
`We use Eq 1, 3, 4, and 34: giving Vr, Apost, epost, and (Vsx,Vsy,Vsz) respectively Also see Fig 1 in that paper for coordinate system`
A line by line review has ensured this is the case.

### Checking For SN Survival

According the documentation:

[Willems et al 2002](http://iopscience.iop.org/article/10.1086/429557/meta): We use eq 21, 22, 23, 24, 25, 26 for checks of SN survival

A line by line check of the code has demonstrated this was done correctly.

## Evolving System

After making sure that the system is successfully created, the binary is check for a reasonable merger time and also give some nominal XYZ direction and it is determined how long and where the system is at merger.

### Time to Merger Peters 1964
[Code Documentation](https://astro-traj.github.io/api/astro_traj.system.html#astro_traj.system.System.setTmerge)
Checked against [Peters 1964](https://doi.org/10.1103/PhysRev.136.B1224)

### Distance of Binary From Center

First, you randomly select from initial XYZ direction.
[Code Documentation](https://astro-traj.github.io/api/astro_traj.system.html#astro_traj.system.System.setXYZ_0)
First, you randomly select the initial velocity.
[Code Documentation](https://astro-traj.github.io/api/astro_traj.system.html#astro_traj.system.System.setVxyz_0)
Then based on Tmerge you solve an ODE and evolve XYZ until merger.
[Code Documentation](https://astro-traj.github.io/api/astro_traj.system.html#astro_traj.system.System.doMotion)

## Checking Offset

[Code Documentation](https://astro-traj.github.io/api/astro_traj.system.html#astro_traj.system.System.check_success)


# System Flag

Two special case runs include setting `--system-flag = 'tangential'` or `--system-flag = 'radial_simple'`.

These special realizations of the code ask the question "Let us imagine the most naive seemingly optimal kick velocity direction of the SN that would result in getting us from some initial galactic offset that is smaller then the observed offset to the observed offset. This is the "radial_simple" case. Conversely, let us imagine the most naive seemingly un-optimal way to get from some initial galactic offset that is smaller then the observed offset to the observer offset." Do not take into account the evolution of the speed of the galaxy and a number of other potential factors. So, we simply do a special toy sampling in kick velocity (uniform 0 to 1000), and initial offset from enter of the galaxy (uniform from 0.001 to observed offset). For a discrete set of realization of Mhs, Mhe, Mcomp and Apre. The kick

This effects the code in the following ways:

If the we assume a tangential system, this will effect the way we select the [initial velocity](https://astro-traj.github.io/api/astro_traj.system.html#astro_traj.system.System.setVxyz_0)

[Code](https://github.com/astro-traj/astro-traj/blob/master/astro_traj/system.py#L299)
```python
if self.sys_flag == 'tangential' or self.sys_flag== 'tangential2':
    vsys = [V_sys*Vp_rot[0]/Vp_rot_tot,V_sys*Vp_rot[1]/Vp_rot_tot,V_sys*Vp_rot[2]/Vp_rot_tot]
```

And in the SN kick calculated here: [Code Documentation](https://astro-traj.github.io/api/astro_traj.system.html#astro_traj.system.System.SN), the kick vector is set as follows:

[Code](https://github.com/astro-traj/astro-traj/blob/master/astro_traj/system.py#L129)
```python
if self.sys_flag == 'radial_simple' or self.sys_flag == 'tangential' or self.sys_flag == 'radial_simple2' or self.sys_flag == 'tangential2':
    Vkx,Vky,Vkz=0,-Vkick,0
```

In LIGOTraj, this effects the code in the following way

[Code](https://github.com/astro-traj/astro-traj/blob/master/bin/LIGOTraj#L151)
```
    if args.sys_flag=='radial_simple' or args.sys_flag=='tangential' or args.sys_flag=='radial_simple2' or args.sys_flag=='tangential2':

        R_dist = np.linspace(0.001,Galaxy['offset'],10)
        Vkick_dist=np.linspace(0,1000,100)
        RV=np.array([[rr,vv] for rr in R_dist for vv in Vkick_dist]).transpose()
        R_dist=RV[0]
        Vkick_dist=RV[1]
```

[Code](https://github.com/astro-traj/astro-traj/blob/master/bin/LIGOTraj#L168)

```
        if args.sys_flag=='tangential' or args.sys_flag=='radial_simple':
            Mns = 1.097
            Mcomp = 1.713
            Mhe = 4.5
            Apre = 2.0
```
[Code](https://github.com/astro-traj/astro-traj/blob/master/bin/LIGOTraj#L182)
```

        if T.sys_flag=='tangential' or T.sys_flag=='tangential2':
            if R>Galaxy['offset']:continue
            T.SN()
            T.setXYZ_0()
            T.setVxyz_0()
            T.flag=9
            T.Tmerge = 0.1*u.Gyr.to(u.s)
            T.doMotion()
            for i in range(len(T.X)):
                TrueOffset = np.sqrt((T.X[i]**2)+(T.Y[i]**2)+(T.Z[i]**2))
                if TrueOffset > Galaxy['offset']*u.kpc.to(u.m):
                    T.Tmerge = T.t[i]
                    T.Rmerge = T.X[i]
                    outdata = T.write_data()
                    f = open(args.outfile+'.dat', 'a')
                    f.write(str(outdata)[1:-1]+'\n')
                    f.close()
                    break
            continue
```
[Code](https://github.com/astro-traj/astro-traj/blob/master/bin/LIGOTraj#L202)
```
        if T.sys_flag=='radial_simple' or T.sys_flag=='radial_simple2':
            if R>Galaxy['offset']:continue
            T.SN()
            T.flag=9
            T.X0,T.Y0,T.Z0=T.R,0.,0.
            T.Vx0,T.Vy0,T.Vz0 = T.V_sys,0.,0.
            T.Tmerge = 0.1*u.Gyr.to(u.s)
            T.doMotion()
            for i in range(len(T.X)):
                if T.X[i]>Galaxy['offset']*u.kpc.to(u.m):

                    T.Tmerge = T.t[i]
                    T.Rmerge = T.X[i]
                    outdata = T.write_data()
                    f = open(args.outfile+'.dat', 'a')
                    f.write(str(outdata)[1:-1]+'\n')
                    f.close()
                    break

            continue
```