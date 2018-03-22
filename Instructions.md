# Table of Contents
**1. Setting up your general_config file**

**2. [Getting Started](#2-getting-started)**

**3. [How to equalize power for same bifurcation levels of KIDs](#3-normalizing-bifurcation-powers)**

**4. [Common issues](#4-common-issues)**


### 2 Getting Started
* Start up the TUI with _python kidPy.py_ (sudo may be required)


### 3 Normalizing bifurcation powers
The software allows you to apply a transfer function to normalize the tone powers so that they are all at the same level. However for taking noise data in the lab or for observing at the telescope you often want to drive all of the resonators at maximum power. Often this is just a little below bifurcation of the resonator. This maximizes the clearance of your detector noise compared to the noise of your amplifier. For various reason you may find that all of your resonators do not bifurcate at the exact same drive power. In this case you would like to normalize the tone powers so that they all bifurcate at the same power for a given digital attenuator setting. 

kidPy contains extra scripts to allow you to do just that.


**Step 0.** 
* Before starting make sure you are at the temperature you want to operate at and have all of your coax lines, attenuators, filters, amplifiers, configured as you want them to stay. Changing these may changed the transfer function of your system invalidating the inverse transfer function you calculate.

**Step 1.** 
Take a power sweep. 
-You want to take a power sweep. This is an iq sweep both a fine sweep and a gain (coarse) sweep at a range of power levels going from reasonably below bifurcation for every resonator to above bifurcation for every resonator. 

* This is accomplished with the script **power_sweep.py**
     
   * Activate it by choosing option 16 from the TUI and typing _power_sweep.py_ when prompted

* Currently power_sweep.py is only set up for labbrick attenuators. When I get my hands on a rudat this will be changed.

**Step 2.** fit the nonlinearity parameter. 

* Now you want to fit the nonlinearity parameter as a function of power. 

* This is accomplished with the script **analyze_power_sweep.py**

   * Call this function with python outside of the TUI in a directory where you would like it store plots and output transfer functions

* This script will output fits for all of the resonators of the non-linearity parameter _a_ versus digital attenuator power

* Fitting is done both in Magnitude space and IQ space. Fitting in magnitude space tends to be more reliable so the program uses the magnitude fits to produce an inverse transfer function that normalizes all of the tone powers so that all of the resonators will all bifurcate at the same power as set by your digital attenuator.  

**Step 3.** take output trans_func and apply it to the frequency comb

* Now you want to apply your transfer function you derived to the systems frequency comb. 

* This is accomplished with the script **apply_custom_transfunc.py**
     
    * Edit transfunc_filename in the top of the script to the name of the transfunc analyze_power_sweep produced.
    * Select option 16 Execute a script from the TUI and type _apply_custom_transfunc.py_ when prompted

* Your transfer function should be applied. 
   * One way to confirm that it is being applied is to what the output of the downsampled tone powers (option 3 of kidPy.py plot)

* Test your transfer function by doing a second power_sweep or a fine_gain.py with analyze = True looking at the output fit_results.pdf to see if all resonators have the same non-linearity parameter (plot on page 3)

**Additional notes**
* last time I tested this for some reason my transfer function was no longer optimum after cycling the fridge. I am not sure if this is because of the KIDs I was testing or not. In theory you should only have to do this one per cooldown. If your Qs change your bifurcation power will also change so if you operate at a different temperature the transfer function may no longer be ideal. 

### 4 Common Issues

* PYTHONPATH issues with sudo. 
  * sudo doesn't preserve your pythonpath. I fixed this with the line below in my .bashrc
  * alias sudo='sudo PYTHONPATH=$PYTHONPATH'

* Non Roach Packet recived
   * this happens to me everytime I restart the computer because it resets my mtu on my ethernet for receiving UDP packets
   * sudo ifconfig eth1 -mtu 9000
   * need to figure out how to set this up permanently 
   * Also check that you mac address and ip address that receive the UDP packets are correct in your general_config








