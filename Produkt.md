# Investorsky watchdog

## Problem
Mnozstvo hobby investorov ( ludia s menej ako 10 bytmi ) sleduju objavujuce sa prilezitosti na trhu s nehnutelnostami rucnym sposobom - raz za cas si otvoria Sreality s predvolenymi filtrami a pri nehnutelnostiach, ktore ich zaujmu, dopocitavaju ROI a navratnost rucne v Exceli

## Riesenie
Automatizovat ich pracu a umoznit vyhladavat uz na zaklade vypocitanych parametrov - byt notifikovany na nehnutelnosti, ktore splnaju ocakavane ROI alebo ine biznisove parametre. 

## Realizacia riesenia
SaaS webova aplikacia, s UI velmi podobnym k realitnym serverom ( mapove zobrazenie, vyhladavaci formular, listing vyhovujucich inzeratov ) a nadvazujucou notifikacnou komponentou ( emaily, SMS, Slack, atd )

## Pricing
Free trial na mesiac, potom plateny. Zacat s jedinym tarifom nacenenym v premiovejsom spektre ( cielovka ma peniaze, kedze chce investovat ), idealne okolo 2 000 Kc mesacne. 

## Ekosystem
* Insidero - postavene na jeho datasete, unlimited requestov zadarmo ( specialny API credentials ), ktore by malo poskytnut vsetky potrebne data
* Appka, ktoru vybudujeme
    * zobrazovanie dat pouzivatelom
    * skladovanie uzivatelskych dat ( watchdogy )
    * vykonavacie kartovych transakcii + vystavovanie faktur
    * odosielanie notifickacii 

## Marketing & Sales
Self service onboarding, vzhladom k cene sluzby urcite nie direct sales. Prezencia vo Facebook skupinach kde sa zdrzuju hobby investori a davanie extra dlheho trialu pre clenov skupiny. Tuto cast je nutne asi najviac domysliet.

## Roadmapa
1. MVP - mat moznost si vyklikat XY watchdogov na rozne oblasti a parametre
2. iteracia - mat moznost sledovat konkretny inzerat a ziskavat k nemu aktualizacie ( zmena ceny, atd )

## Dalsie myslienky
* Bol by som rad, ak by tato aplikacia prezentovala schopnosti Insidero API a preto sa mi javi ako dobry napad dat jej zdrojove subory ako open source na GitHub ( win aj pre teba, kedze sa mozes tym prezentovat ). Co zabrani tomu, aby niekto zobral tie zdrojaky a zalozil si konkurenciu? Naklady - musel by platit Insidero, cize by mal zasadne mensiu marzu a nedava to biznisovo uplne zmysel.
