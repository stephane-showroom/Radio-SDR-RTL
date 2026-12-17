# Chain-SDR-RTL
Une clé RTL-SDR enchaîne trois étages : un front-end passif (protection, alimentation d'antenne, aiguillage de bande), un tuner R828D qui ramène le signal RF vers une fréquence intermédiaire (FI) basse, et le RTL2832U qui numérise la FI, la transpose en bande de base I/Q puis l'envoie en USB. En mode SDR, toute la démodulation DVB-T du RTL2832U
