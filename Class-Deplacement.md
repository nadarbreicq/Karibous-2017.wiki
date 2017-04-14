# class `Deplacement` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  Deplacement(int dirRight,int dirLeft,int stepRight,int stepLeft,int mode,int entreAxe,int diametreRoue,int reduction)` | 
`public bool run()` | 
`public void setMaxSpeed(unsigned long speed)` | 
`public void setAcceleration(unsigned long accel)` | 
`public void turnGo(long angle,long distance)` | 
`public void goTo(long X,long Y,long orientation)` | 
`public void setMaxPercentageProfil(char percentage)` | 
`public void turn(long angle)` | 
`public void go(long distance)` | 
`public void setNbStep(int nbStep)` | 
`protected void enableOutputs()` | 
`protected void Step()` | 
`protected void distanceToStep(long distance)` | 
`protected void setDirection()` | 
`protected void computeSpeedAccel()` | 

## Members

#### `public  Deplacement(int dirRight,int dirLeft,int stepRight,int stepLeft,int mode,int entreAxe,int diametreRoue,int reduction)` 





#### `public bool run()` 



Fonction permettant de mettre à jour la position du robot en fonction de la vitesse, de l'acceleration et de la position demandée. A appeler le plus souvent possible et au moins une fois par pas. 
#### Returns
Vrai si la distance n'est pas encore atteinte. Faux si la distance est atteinte

#### `public void setMaxSpeed(unsigned long speed)` 



Définie la vitesse maximum de rotation du robot 
#### Parameters
* `speed` Vitesse de rotation en pas/s

#### `public void setAcceleration(unsigned long accel)` 



Définie la valeur de la pente d'acceleration et de déceleration des moteurs 
#### Parameters
* `accel` Acceleration en pas /s2

#### `public void turnGo(long angle,long distance)` 



Permet de faire bouger le robot selon la méthode "turn and go" : rotation puis déplacement 
#### Parameters
* `rot` rotation en degrées 


* `dist` distance en pas

#### `public void goTo(long X,long Y,long orientation)` 



Permet de faire aller le robot en X,Y relatif avec une orientation 
#### Parameters
* `X` Coordonnée X souhaitée 


* `Y` Coordonnée Y souhaitée 


* `orientation` Orientation souhaitée

#### `public void setMaxPercentageProfil(char percentage)` 



Définit le poucentage du profil de vitesse à vitesse maximum constante 
#### Parameters
* `percentage` Pourcentage du profil entre 0 et 100

#### `public void turn(long angle)` 



Fait tourner le robot autour du centre de l'essieu d'un nombre de pas. 
#### Parameters
* `angle` Angle en pas.

#### `public void go(long distance)` 





#### `public void setNbStep(int nbStep)` 





#### `protected void enableOutputs()` 





#### `protected void Step()` 



Réalise un step en envoyant une impulsion sur les pattes de "step" des drivers. Le temps de l'impulsion est définie par la variable _minPulseWidth

#### `protected void distanceToStep(long distance)` 



convertit la distance en mm en pas moteur en fonction des parametres du robot 
#### Parameters
* `distance` distance en mm

#### `protected void setDirection()` 





#### `protected void computeSpeedAccel()` 





