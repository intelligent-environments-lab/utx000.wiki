The UTX000 study encompasses a wide variety of variables and researchers each with their own unique goals and hypotheses. This particular page focuses on research conducted by the author of this repository and related efforts. 

# Ventilation in Bedrooms
While determining ventilation in the participants' bedrooms might seem straight-forward, the calculations involve combining environmental data from BEVO Beacons, participant physiology from Fitbit, demographics from REDCap, and GPS positioning from Beiwe. The particulars are explained in more depth in the following sections.

## Calculating CO2 Rates
This exercise is an excellent example of combining data from multiple (4) modalities to gain a greater understanding of a participants' environment. 

### Ventilation from CO2 
CO2 can be used to determine ventilation rates by two main methods:
1. Steady-State
2. Decay

The former requires that a steady-state CO2 concentration is reached, while the latter assumes a source of CO2 is "turned off" in the space. Both methods utilize a single-zone mass balance, but with different assumptions/variables used.

### Participants - the CO2 Source
In this case, the source of CO2 is the participant in their bedroom. The emission rate of CO2 in exhaled breath can be determined based on the body-mass-ratio (BMR) of the participants, their activity level (sleeping in this case - MET=0.95), and their sex. All this information can be gathered from the participants' Fitbit records and the information provided when enrolling in the study on REDCap. 

### Anyone Home?
Since participants are the CO2 source, we have to ensure that they are home and asleep. GPS from Beiwe can be used to confirm that participants are at the address they provided when enrolling and we can use the CO2 data from the BEVO Beacons only during times when Fitbit reports the participants are asleep. 

## Results
We show two figures here that show the ventilation rates determined from the steady-state method and the decay method. Both methods show measurements within the typical/required rates. 

![Ventilation_Rates](https://github.com/intelligent-environments-lab/utx000/blob/master/reports/conferences/ASHRAESummer_2020/ventilation_rates_cleaned.pdf)
