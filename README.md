# Titre : 
--- Pseudowire L2Circuit Project Between 2 Sites --- Juniper
#
# Niveau : Débutant
Le But du Lab est de déployer et configurer Pseudowire L2Circuit entre 2 sites
#
# Contexte technique
* ISIS est utilisé comme IGP sur la partie Backbone MPLS
* Au sein du Backbone, les interfaces ge-0/0/* et lo0.0 sont configurées pour le ldp et mpls
* Peering ISIS via les interfaces lo0.0 des différents PEs au sein du Backbone 
* ISIS utilisé comme IGP au sein du Backbone entre PEs pour garantir la connectivité Inter-PEs
* OSPF utilisé entre les Sites (Site 1 et Site 2) pour assurer la connectivité entre CEs
* Les liens vituels Pseudowire passent entre les PEs (PE1 , PE2 , PE3 , PE4) 
* Pseudowires : CE1->PE1->PE2->CE2  || Pseudowires : CE1->PE3->PE4->CE2
#
# Objectifs du lab
* Routage Lan et Backbone
* Configurer le protocole L2Circuit sur les interfaces des PEs qui pointent vers les CEs
* Assurer l'acheminement du trafic entre sites via le Backbone
* Vérifications et Tests
#
