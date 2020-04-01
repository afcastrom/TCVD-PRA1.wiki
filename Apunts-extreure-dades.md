# -*- coding: utf-8 -*-
"""
Created on Tue Mar 31 17:51:01 2020

@author: salva
"""


#Analitzar el contingut en brut
from bs4 import BeautifulSoup 
import requests



page=requests.get('https://www.autoscout24.es/lst?sort=standard&desc=0&ustate=N%2CU&size=20&page=1&cy=E&atype=C&')

soup = BeautifulSoup(page.content,"html.parser")


tags = soup.find_all('div', class_='cldt-summary-vehicle-data')
precios = soup.find_all('span', {'data-item-name': 'price'})

for i in range(len(precios)):    
    precio=precios[i].text
    datos=tags[i].text
    
    print(precio,datos)
     