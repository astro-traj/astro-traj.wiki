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
    - [Check that conservation of energy is obeyed](#check-that-conservation-of-energy-is-obeyed)
  - [Checking Offset](#checking-offset)
- [Exploring Seemingly Optimal SN Kick Velocities](#exploring-seemingly-optimal-sn-kick-velocities)
- [Backward Modeling](#backward-modeling)

_****Status: October 11 2017: 3:14 AM UTC****_
_****Carl and Scotty sign off on this code repository. A line by line code review was done to ensure that paper references were cross checked and added, that the sampling of initial conditions, forward modeling, checks of conservation of energy, and projections of the location of the system of the galaxy onto the xy plane was done correctly. Please see below for more details on some aspects of the method and code that executes the method. In addition, please see the online docs page for an in depth exploration. [Online Docs](https://astro-traj.github.io/examples/index.html#)****_

# Introduction

The scenario this code attempts to address is the following. Say you observed a binary system in a galaxy that was a certain off-set from the center of that galaxy. You also have information about the masses of the system you observed. What, if anything, can you say about some of the properities of the system at its initial creation in the galaxy. Specifically, at the creation of the larger component mass of the system via a Supernova. The properities of the system at this stage that one needs to sample over inclue such as pre-supernova semi major axis, supernova kick, Mass of pre-supernova helium star, etc.

In order to accomplish this, one would need to load in properities of the galaxy in which this system was created. For example this includes information such as:

    'Mspiral' # mass of the spiral (Msun) # NOTE: this information is not available, for now set to 0
    'Mbulge' # Mstellar from 2MASS (Msun)
    'Mhalo'  # Mhalo from 2MASS (Msun)
    'D1':    # major axis from 2MASS (arcmin)
    'D2':    # minor axis from 2MASS (arcmin)

    >>> Galaxy = constr_dict.galaxy(galaxy_name, samples, r_eff, offset, h)

This is done using galaxy(). In addition to creating a dictionary of galaxy properities, we must assume a Galaxy model for this galaxy. The current model that is implemented and works is Hernquist Hernquist_NFW().:

    >>> gal=Hernquist_NFW(Galaxy['Mspiral'], Galaxy['Mbulge'], Galaxy['Mhalo'], Galaxy['R_eff'], h, rcut=100)

Once, the galaxy and galaxy model is selected it is now time to sample over a large set of initial conditions of the system that you observed. These initial conditions include, the mass of pre supernova helium star, the kick velocity of the supernova, the pre supernova semi major axis, initial distance from center of galaxy. After creating these intiail conditions we evolve the system to see if a.) there is a merger within some reasonable time (<14 Giga years) and b.) it merged at the appropriate off-set (with some error) from the center of the galaxy. The only value sampled over in the following section that is not relevant to the initial conditions of the system that you observed is the distance uncertianity of the hose galaxy (which impacts the uncertainity in the observed off set). This value is not necessary as fixed inflated errors bars can be used in order to be “safe”. In the following sections, we dive into the code used to accomplish this.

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

There are 3 available methods used: ‘maxwellian’, ‘uniform’, and ['beniamini2'](https://arxiv.org/pdf/1510.03111.pdf#equation.4.7). Beniamini2 draws from two distributions corresponding to low eccentricity (ECS) and high eccentricity (CCSN) for the pre supernova Helium Star and Kick Velocity Distributions. It does so in a  60 40 split which is motivated by the number of such systems we observe in the Milky Way (6 and 4) which is shown in [Figure 2](https://arxiv.org/pdf/1510.03111.pdf#figure.2). The initialized values for the distribution are motivated form the paper were the deltaM_0 and Vkick_0 for ECS that corresponded to the maximum likelihood where 0.1 and 5.0, respectively, and the deltaM_0 and Vkick_0 for ECS that corresponded to the maximum likelihood for the CCSN were 1.0 and 158.0 respectively.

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


There are 3 available methods used: ‘maxwellian’, ‘uniform’, and ['beniamini2'](https://arxiv.org/pdf/1510.03111.pdf#equation.4.7). Beniamini2 draws from two distributions corresponding to low eccentricity (ECS) and high eccentricity (CCSN) for the pre supernova Helium Star and Kick Velocity Distributions. It does so in a  60 40 split which is motivated by the number of such systems we observe in the Milky Way (6 and 4) which is shown in [Figure 2](https://arxiv.org/pdf/1510.03111.pdf#figure.2). The initialized values for the distribution are motivated form the paper were the deltaM_0 and Vkick_0 for ECS that corresponded to the maximum likelihood where 0.1 and 5.0, respectively, and the deltaM_0 and Vkick_0 for ECS that corresponded to the maximum likelihood for the CCSN were 1.0 and 158.0 respectively.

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
Second, you randomly select the initial velocity.
[Code Documentation](https://astro-traj.github.io/api/astro_traj.system.html#astro_traj.system.System.setVxyz_0)
Then based on Tmerge you solve an ODE and evolve XYZ until merger.
[Code Documentation](https://astro-traj.github.io/api/astro_traj.system.html#astro_traj.system.System.doMotion)

From Reviewer Carl Haster

```
[9/25/17, 6:57:04 PM] Carl-Johan Haster: in here https://astro-traj.github.io/_modules/astro_traj/system.html#System.getVcirc, do the X,Y,Z coordinates come with the correct mass scaling (yes)
[9/25/17, 6:57:16 PM] Carl-Johan Haster: Since ‘mv2/r = -grad_r(U)’ is used to get v
[9/25/17, 7:02:00 PM] Carl-Johan Haster: I’ve checked https://astro-traj.github.io/_modules/astro_traj/system.html#System.setVxyz_0, and the code is doing what it says in its description
```

## Check that conservation of energy is obeyed

For each evolved binary the  fractional difference in total energy between its initial and final state is computed. This is recorded both as a system flag (output in the final data), if the deltaE is greater than the default 1e-3, as well as the maximum energy_diff for the entire binary population is printed out.

[Code Documentation](https://astro-traj.github.io/api/astro_traj.system.html#astro_traj.system.System.energy_check)

## Checking Offset
Finally, You have a location for where in the galaxy your system merged. It is in XYZ so project onto XY plane and check if it matches to the observed off set (with some uncertainty in that offset accounted for)
[Code Documentation](https://astro-traj.github.io/api/astro_traj.system.html#astro_traj.system.System.check_success)


# Exploring Seemingly Optimal SN Kick Velocities

Two special case runs include setting `--system-flag = 'tangential'` or `--system-flag = 'radial_simple'`.

These special realizations of the code ask the following questions: "Let us imagine the most seemingly optimal kick velocity direction of the SN that would result in getting us from some initial galactic offset that is smaller than the observed offset to the observed offset. This is the "radial_simple" case and it means that all of the kick velocity is "straight out" in the x direction. Conversely, let us imagine the most seemingly unoptimal way to get from some initial galactic offset that is smaller than the observed offset to the observed offset. This is the tangential case, which means all of velocity is perpendicular to the orbit." How would one explore the results from such systems? 

We simply do a special toy sampling in kick velocity (uniform 0 to 1000), and initial offset from center of the galaxy (uniform from 0.001 to observed offset).
[Code](https://github.com/astro-traj/astro-traj/blob/master/bin/LIGOTraj#L151)

```
if args.sys_flag=='radial_simple' or args.sys_flag=='tangential' or args.sys_flag=='radial_simple2' or args.sys_flag=='tangential2':

    R_dist = np.linspace(0.001,Galaxy['offset'],10)
    Vkick_dist=np.linspace(0,1000,100)
    RV=np.array([[rr,vv] for rr in R_dist for vv in Vkick_dist]).transpose()
    R_dist=RV[0]
    Vkick_dist=RV[1]
```

Obviously, these assumptions will impact what initial Vsys and Vx is assumed. For radial X0 is initial offset and vX0 is Vsys. [Code](https://github.com/astro-traj/astro-traj/blob/master/bin/LIGOTraj#L202)

```python
        if T.sys_flag=='radial_simple' or T.sys_flag=='radial_simple2':
            if R>Galaxy['offset']:continue
            T.SN()
            T.flag=9
            T.X0,T.Y0,T.Z0=T.R,0.,0.
            T.Vx0,T.Vy0,T.Vz0 = T.V_sys,0.,0.
            T.Tmerge = 0.1*u.Gyr.to(u.s)
            T.doMotion()
```

For tangential, X.Y.Z and Vz,Vy,Vz are calculated as normal 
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
```
but Vsys is
[Code](https://github.com/astro-traj/astro-traj/blob/master/astro_traj/system.py#L299)
```python
#Rotate by omega while keeping perpendicular to R
Vp_rot = (Vp*np.cos(omega)) + (np.cross(k,Vp)*np.sin(omega))
Vp_rot_tot = np.sqrt((Vp[0]**2)+(Vp[1]**2)+(Vp[2]**2))
if self.sys_flag == 'tangential' or self.sys_flag== 'tangential2':
    vsys = [V_sys*Vp_rot[0]/Vp_rot_tot,V_sys*Vp_rot[1]/Vp_rot_tot,V_sys*Vp_rot[2]/Vp_rot_tot]
```

And in the SN kick calculated here: [Code Documentation](https://astro-traj.github.io/api/astro_traj.system.html#astro_traj.system.System.SN), the kick vector is set as follows:

[Code](https://github.com/astro-traj/astro-traj/blob/master/astro_traj/system.py#L129)
```python
if self.sys_flag == 'radial_simple' or self.sys_flag == 'tangential' or self.sys_flag == 'radial_simple2' or self.sys_flag == 'tangential2':
    Vkx,Vky,Vkz=0,-Vkick,0
```

In addition, we check this toy sampling for a discrete set of realization of Mhs, Mhe, Mcomp and Apre.
[Code](https://github.com/astro-traj/astro-traj/blob/master/bin/LIGOTraj#L168)

```python
        if args.sys_flag=='tangential' or args.sys_flag=='radial_simple':
            Mns = 1.097
            Mcomp = 1.713
            Mhe = 4.5
            Apre = 2.0
```

# Backward Modeling

Backward modeling would be to say let us start with a system of known quantity (i.e. observed offset and some T merge) and see if we can work backwards and retrieve our initial conditions.
The assumptions made in the type of systems and the modeling of the velocity of the binary (F=ma), are simple enough that checks in the forward modeling such as conservation of energy are enough to ensure the sanity of the code.