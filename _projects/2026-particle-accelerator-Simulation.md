---
layout: project
title: Particle Accelerator Simulation
description: Python Program
technologies:
  - Adobe Illustrator

featured: true   # change to true to always show this project on your home page
image: /assets/images/Figure_2.png
imagealt: plot generated from draft code
---

> 📈 **Example plot.** This is an example output of the program. This plot represents the trajectory of 100 particles through one focusing quadrupole magnet depending on initial y position.

This summer, I returned to University of Maryland Radiation Facilities to create a simulation to help visualize the beam trajectory in the Electron Linear Accelerator. 

The project is a work in progress and utilized techniques from CS 1112: Introduction to Computing: An Engineering and Science Perspective. Is is a work in progress, and I invite any tips on efficient coding as well as particle sciences.

The 'path' command creates two graphs, one representing the (x,s) axis of particle trajectory and the other representing the (y,s). The 'spot' command creates a graph of the final (x,y) positions representing the beam spot as it reaches the target.

```python
import numpy as np
import random as random
import math as math
import matplotlib.pyplot as plt


class Particle:
    def __init__(self, x, x_prime, y, y_prime):
        '''
        Parameters
        ----------
        x : float
            initial x position of the particle in meters
        x_prime: float
            initial x angle/momentum of particle in radians
        
        y : float
            initial y position of the particle in meters
        y_prime: float
            initial y angle/momentum of particle in radians
        
        -------
        '''
        
        self.x=x
        self.position= [[x],[x_prime]]
        self.y=y
        self.y_position=  [[y],[y_prime]]
        
    def change_position(self, new_position):
        '''
        Parameters
        ----------
        changes x and x prime to new values, returns none
        
        new_position : 2x1 numpy array
            new x and x prime values
        -------

        '''
        self.x=new_position[0][0]
        self.position= new_position
    
    def change_y(self, new_position):
        '''
        changes y and y prime to new values, returns none
        Parameters
        
        ----------
        new_position : 2x1 numpy array
            new y and y prime values
        -------
        '''
        self.y=new_position[0][0]
        self.y_position=new_position

class Dipole():
    def __init__(self, position, rad_of_curvature, yrad):
        '''
        The UMD linac has two dipole magnets at the same position along the beam
        line. One focuses in the x direction, and the other in the y direction.
        The Dipole class takes inputs for the radius of curvature for each magnet.
        
        Parameters
        ----------
        position : float
            z (or s) position of dipoles
        rad_of_curvature : float
            Radius of curvature in the x direction
        yrad : float
            Radius of curvature in the y direction
        -------
        '''
        self.length=position
        self.rad=rad_of_curvature
        self.yrad=yrad
        

class Quadripole():
    def __init__(self, position, focal_length, fd):
        '''
        Parameters
        ----------
        position : float
            z (or s) position of quadrupole in meters
        focal_length : float
            focal length of 
        fd : string 
            'F' or 'D' corresponding to whether the magnet is focusing or defocusing
        -------
        '''
        self.length=position
        self.focal_length=focal_length
        self.fd=fd
    
class Accelerator:
    
    def __init__(self, magnets, acc_length):
        
        '''
        Parameters
        ----------
        magnets : list of Quadupole and Dipole instances
            list of magnets ordered by distance along beamline (closest to furthest
                                                                in meters)
        acc_length : float
            length particle travels to reach target in meters
        -------
        '''
        self.magnets=magnets
        self.acc_length=acc_length
    
    def through_drift_region(self,s, particle):
        '''
        uses thin lens model to determine new position of particle through drift
        length s. Then uses change_position and change_y functions to update 
        particle to the new position
        Parameters
        ----------
        s : float
            drift length that particle travels through
        particle : Particle instance
            particle that is being affected
        -------
        '''
        Mxdrift=np.array([[1,s],
                         [0,1]])
        newx_position= Mxdrift @ particle.position
        Mydrift=np.array([[1,s],
                         [0,1]])
        
        newy_position= Mydrift @ particle.y_position
        particle.change_y(newy_position)
        particle.change_position(newx_position)
        
    def through_quadripole(self, quadripole, particle):
        '''
        Uses thin lens model to determine new position of a particle through a 
        quadupole of focal length f. 
        
        Parameters
        ----------
        quadripole : Quadrupole Instance
        particle : Particle Instance
            particle that is being affected

        -------
        '''
        f= quadripole.focal_length
        if quadripole.fd =='F':
            Mqx=np.array([[1, 0],
                        [-1/f, 1]])
            Mqy=np.array([[1, 0],
                         [1/f, 1]])
        elif quadripole.fd == 'D':
            Mqx=np.array([[1, 0],
                         [1/f, 1]])
            Mqy=np.array([[1, 0],
                        [-1/f, 1]])
        
        newy_position= Mqy @ particle.y_position  
        particle.change_y(newy_position)
        newx_position = Mqx @ particle.position
        particle.change_position(newx_position)        
    
    def through_dipole(self, dipole, particle, s):
        '''
        Similarly, uses thin lens model to determine new position of a particle 
        through a dipole magnet with radius of curvature rad. ALL DIPOLE MAGNETS
        ARE CURRENTLY TURNED OFF.
        
        '''
        theta=s/dipole.rad
        Mdx= np.array([[math.cos(theta), dipole.rad*math.sin(theta)],
                      [(-1/dipole.rad)*math.sin(theta), math.cos(theta)]])
        Mdy= np.array([[math.cos(theta), dipole.yrad*math.sin(theta)],
                      [(-1/dipole.yrad)*math.sin(theta), math.cos(theta)]])
        
        newy_position = Mdy @ particle.y_position
        particle.change_y(newy_position)
        newx_position = Mdx @ particle.position
        particle.change_position(newx_position)
        
    def create_particles(self,num, mini, maxi):
        '''
        Creates a list of particles of length num. Particle x and y values are
        generated randomly and are appended to the list if they fall within
        the cross section of the beam pipe (the beam pipe has a diameter of .0127m).
        Initial x momentum and y momentum are currently set to zero, but should
        be randomly distributed angles between 'mini' and 'maxi'.

        Parameters
        ----------
        num : Int
            Number of particles to be generated
        maxi : float
            largest initial angle where particle is still within the beam
        mini : float
            Negative of largest angle where particle is still within the beam
        -------
        Returns list of particle instances
        '''
        particle_list=[]
        
        num_p=0
        while num_p <= num:
            
            int_xmom=random.uniform(mini,maxi)
            int_ymom=random.uniform(mini,maxi)
            int_xpos=random.uniform(-0.0127/2,0.0127/2)
            int_ypos=random.uniform(-0.0127/2,0.0127/2)
            
            if (int_xpos)**2+int_ypos**2<=(0.0127/2)**2 and int_xmom**2+int_ymom**2<=(.09**2):
                particle_list.append(Particle(int_xpos,int_xmom ,int_ypos,int_ymom))
                num_p=num_p+1
            
        return particle_list
    
    def go_through(self, s_step, num_particles, mini, maxi):
        '''
        Parameters
        ----------
        s_step : float
            *read desc. below
        num_particles : int
            Number of particles to be simulated
        maxi : float
            largest initial angle where particle is still within the beam
        mini : float
            Negative of largest angle where particle is still within the beam
        * check create_particles function for more about mini and maxi
        -------
        Returns a tuple containing three lists of coordinates (x, y, s). The
        length of the list corresponds with your chosen s_step. *A smaller s_step
        means that more intermediate coordinates will be generated. Since floats
        become less accurate the smaller they are, an allowance of 10^-3 is used
        to determine whether the particle is at a position with a magnet or not.(
            this can also be changed depending on how large the s_step is)

        '''
        particles=self.create_particles(num_particles, mini, maxi)
        list_of_xlists=[]
        list_of_ylists=[]
        for particle in particles:
            x_list=[particle.x]
            y_list=[particle.y]
            s_list=[0]
            s=0
            mag=0
            while s<=self.acc_length:
                if mag<len(self.magnets) and (abs(s-self.magnets[mag].length)<=10**-3 or (self.magnets[mag].length<s and self.magnets[mag].length>s-s_step)):
                    if isinstance(self.magnets[mag], Quadripole) and self.magnets[mag].focal_length is not None:
                        self.through_quadripole(self.magnets[mag], particle)
                        mag=mag+1
                    elif isinstance(self.magnets[mag], Dipole):
                        self.through_dipole(self.magnets[mag],particle, s_step)
                        mag=mag+1
                else:
                    self.through_drift_region(s_step, particle)
                x_list.append(particle.x)
                y_list.append(particle.y)
                s=round(s+s_step, 4)
                s_list.append(s)
            list_of_xlists.append(x_list)
            list_of_ylists.append(y_list)
        return(list_of_xlists, list_of_ylists, s_list)
            
            
    def plot_particles(self, s_step, num_particles, mini, maxi, bt, fl,rf1, rf2): 
        '''
        This function uses the go_through function to generate graphs showing 
        the trajectory of a new number of particles through an accelerator. 

        New Parameters
        ----------
        bt : string ('trajectory'/'path' or 'spot')
            if bt is 'trajectory' or 'path', it will generate a line graph 
            using all intermediate positions, if bt is 'spot', it will generate
            a scatter plot with only the last positions of each particle. This 
            is meant to represent the beam spot that will hit the target.
        fl : Float
            Focal length of magnet, just for labeling a graph to make sure it
            looks how it should.
        rf1 : Float
            Radius of curvature (also for labeling purposes, currently set to None
                                 because both Dipole magnets are turned off)
        rf2 : Float
            Second radius of curvature (also set to None)

        Returns
        -------
        None.

        '''
        
        
        (list_of_xlists, list_of_ylists, s_list)=self.go_through(s_step, num_particles, mini, maxi)
        if bt== 'trajectory' or bt=='path':
            fig, ax1 = plt.subplots()
            
            fig2, ax2 = plt.subplots()
            
            for x_list in list_of_xlists:
                ax1.plot(s_list,x_list,c=(random.random(),random.random(), random.random()))
                
            ax1.set_xlabel('Acc Length (m)')
            ax1.set_ylabel('x position')
            ax1.set_title(f'x trajectory vs accelerator length (f:{fl}, r:{rf1}, r:{rf2})')

            
            
            for y_list in list_of_ylists:
                ax2.plot(s_list,y_list,c=(random.random(),random.random(), random.random()))
                
            ax2.set_xlabel('Acc Length (m)')
            ax2.set_ylabel('y position')
            ax2.set_title(f'y trajectory vs accelerator length (f:{fl}, r:{rf1}, r:{rf2})')
            plt.show
        
        elif bt== 'spot':
            y_fin=[]
            x_fin=[]
            for item in list_of_xlists:
                x_fin.append(item[-1])
                
            for item in list_of_ylists:
                y_fin.append(item[-1])
            fig, ax3 = plt.subplots()
            ax3.scatter(y_fin,x_fin, alpha=.5)
            plt.show
           
#script:
fl=4.34 #focal length determined by measuring magnetic field strength of our magnet
rad_of_curv=20.059 #radius 1 and 2 calculated using our magnet's measurements
rad_of_curv2=27.301

magnets= [Dipole(1.8, rad_of_curv,  rad_of_curv2), Quadripole(2.29, fl, 'D'), 
          Quadripole(2.54,None , 'F'), Quadripole(4.57, None, 'F'), 
          Quadripole(5.08 , None, 'D') ]

acc_length=7
my_acc=Accelerator(magnets,acc_length)

step=.01
num_particles=100

#mini and maxi represent the max angle in order for the particle to be within 
#the beam. Currently set to zero because we are unsure to determine these values
#and the distribution within them
mini=0
maxi=0
#my_acc.plot_particles(step,num_particles, mini, maxi, 'spot', fl)
my_acc.plot_particles(step,num_particles, mini, maxi, 'path', fl, None, None)
```


