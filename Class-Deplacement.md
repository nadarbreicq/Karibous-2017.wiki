# class `Deplacement` {#class_deplacement}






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

#### `public  Deplacement(int dirRight,int dirLeft,int stepRight,int stepLeft,int mode,int entreAxe,int diametreRoue,int reduction)` {#class_deplacement_1a89aa7394102665f2b9217283a4eb90f5}





#### `public bool run()` {#class_deplacement_1a1d6e33226c4837088168341fbd9a3d95}



Fonction permettant de mettre à jour la position du robot en fonction de la vitesse, de l'acceleration et de la position demandée. A appeler le plus souvent possible et au moins une fois par pas. 
#### Returns
Vrai si la distance n'est pas encore atteinte. Faux si la distance est atteinte

#### `public void setMaxSpeed(unsigned long speed)` {#class_deplacement_1aef7913bd019404c430043d384611b422}



Définie la vitesse maximum de rotation du robot 
#### Parameters
* `speed` Vitesse de rotation en pas/s

#### `public void setAcceleration(unsigned long accel)` {#class_deplacement_1a32473a1c0f69aee2d3c697f64e54be82}



Définie la valeur de la pente d'acceleration et de déceleration des moteurs 
#### Parameters
* `accel` Acceleration en pas /s2

#### `public void turnGo(long angle,long distance)` {#class_deplacement_1a2551fc48792ae29f6521bd74d9322b61}



Permet de faire bouger le robot selon la méthode "turn and go" : rotation puis déplacement 
#### Parameters
* `rot` rotation en degrées 


* `dist` distance en pas

#### `public void goTo(long X,long Y,long orientation)` {#class_deplacement_1a26b3ea89348b07bd6575886766888a0d}



Permet de faire aller le robot en X,Y relatif avec une orientation 
#### Parameters
* `X` Coordonnée X souhaitée 


* `Y` Coordonnée Y souhaitée 


* `orientation` Orientation souhaitée

#### `public void setMaxPercentageProfil(char percentage)` {#class_deplacement_1ae667960cbffb0252eca02bd718130d83}



Définit le poucentage du profil de vitesse à vitesse maximum constante 
#### Parameters
* `percentage` Pourcentage du profil entre 0 et 100

#### `public void turn(long angle)` {#class_deplacement_1a0453b24fcf218a695f9aed36d2354623}



Fait tourner le robot autour du centre de l'essieu d'un nombre de pas. 
#### Parameters
* `angle` Angle en pas.

#### `public void go(long distance)` {#class_deplacement_1aec50cd8d856a1cd48394482f273c1a60}





#### `public void setNbStep(int nbStep)` {#class_deplacement_1a0bbdb2bb53503fbe80be74812e596514}





#### `protected void enableOutputs()` {#class_deplacement_1a154a7c5b3cb9c8195a4a69c2356b5c3b}





#### `protected void Step()` {#class_deplacement_1a443ed9dd512b7b8353bc2e801b5bf371}



Réalise un step en envoyant une impulsion sur les pattes de "step" des drivers. Le temps de l'impulsion est définie par la variable _minPulseWidth

#### `protected void distanceToStep(long distance)` {#class_deplacement_1a1a3236d13b2712bf63927c59b01f1e00}



convertit la distance en mm en pas moteur en fonction des parametres du robot 
#### Parameters
* `distance` distance en mm

#### `protected void setDirection()` {#class_deplacement_1a6a46cee16f368917cfa920a8336220a1}





#### `protected void computeSpeedAccel()` {#class_deplacement_1ac35b2bdce9ab731514456bdd4b474586}





