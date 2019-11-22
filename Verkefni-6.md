# Pushbutton (Digital Input) 
1. Hnappinn myndi hætta að virka, og ljósið væri stöðugt kveikt.
2. Annars hættir takkinn að virka.
3. if (buttonState == HIGH)  --->  if (buttonState == LOW)

# Potentiometer (Analog Input)
1. ADC er kerfi sem breytir Analog merki, t.d. hljóði sem tekinn er upp með hljóðnema eða ljós inn á stafræna myndavél,
2. 

# Using the Serial Monitor
1. Þessi frumbreytan segir Arduino hversu hratt á að miðla, og ef að þú ert með til dæmis (9600) þá keyrir hún það marga bita á sekúndu, eftir að ég breytti um gildið þá stoppar forritið að keyra.

# Photoresistor (Analog Input)
1. (analogWrite) tekur tvö rök, PIN númer (9 í okkar tilviki), og gildi til að skrifa, sem ætti að vera á milli 0 og 255. 
   map()  tekur fimm rök: númerið til að meta, væntanlegt lágmark og áætlað hámark, og æskilegar lágmarks-og hámarksgreiðslur. map() virka í okkar tilviki er að meta komandi sensorValue, og gera sumir kross margföldun til að skala framleiðsla niður frá 0-1023 til 0-255.

# Ultrasonic Distance Sensor
1. Eina sem að ég hef eitt úr var inc. kóða.
2. pulseIn () les púlsmæli á pinna. Til dæmis, ef gildi er hátt, pulseIn () bíður fyrir pinna til að fara frá LOW til HIGH, byrjar tímasetningu, þá bíður pinninn að fara LOW og stoppar tímasetningu. Skilar lengd púlsins í míkrósekúndum eða gefur upp og skilar 0 ef enginn heill púls barst innan tímaliða.

# Project 5: Mood Cue (servo motor)
1. Starf afþétti er að bæla hár-tíðni hávaða í örorkumerki. Ef aflgjafa lækkar tímabundið, getur þéttis framboðið afl við rétta spennu.
2. Vegna þess að stjórna kerfi PWM stöðu pulsur er ekki hægt að flytja beiðnir yfir handahófi svið.

# Project 6: Light Theremin (hátalari og ljósviðnám)
1. Duty cycle eða orkuferill er brotaþoli á einu tímabili þar sem merki eða kerfi er virkt. Duty cycle er almennt gefin upp sem prósenta eða hlutfall. Duty cycle tengist á burt tíma, ekki tíðni. Hver tíðni hefur mismunandi tíma, hærra þýðir styttri tímar, lægri þýðir lengri tími
2. Tíðni er mæld með fjölda hljóðbylgjum á einni sekúndu, sem kallast Hertz.

# Tenglar á vídeoin.
1. https://www.youtube.com/watch?v=-RQDXxy9foU (Push Button)
2. https://www.youtube.com/watch?v=KnvWq1UYi0A (Potentiometer)
3. https://www.youtube.com/watch?v=mv1UaGYIiFM (Serial Monitor)
4. https://www.youtube.com/watch?v=7Hi6qcCHDhI (Ultrasonic Range Meter)


