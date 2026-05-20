//omformulere!

# Introduksjon til datatyper og lister i JavaScript

Når vi programmerer, må vi ofte holde styr på forskjellige typer informasjon. I JavaScript finnes det flere **datatyper** som lar oss jobbe med tall, tekst og mer. Å forstå disse typene er viktig for å kunne lage god kode. 

## 1. Primitive datatyper
JavaScript har seks primitive datatyper:

- **Number**: Brukes for tall, enten de er heltall (som 5) eller desimaltall (som 3.14).
  ```javascript
  let age = 30;
  let pi = 3.14;
  ```

- **String**: Brukes for tekst. Teksten må være inni anførselstegn (enten `""` eller `''`)
  ```javascript
  let name = "Ola Nordmann";
  ```

- **Boolean**: Brukes for verdier som er enten `true` (sant) eller `false` (usant).
  ```javascript
  let isStudent = true;
  ```

- **Null**: Representerer en tom eller ikke-eksisterende verdi.
  ```javascript
  let emptyValue = null;
  ```

- **Undefined**: Brukes når en variabel er deklarert, men ikke tildelt noen verdi ennå.
  ```javascript
  let notAssigned;
  ```

- **Symbol**: En spesiell, unik datatype som brukes sjeldnere.

## 2. Arrays (Lister)
En **array** er en samling av flere verdier i én variabel. Dette gjør det letter å jobbe med flere verdier på én gang. Arrays kan inneholde alle typer data, inkludert andre arrays.

```javascript
let fruits = ["Eple", "Banan", "Appelsin"];
```

### Tilgang til elementer i en array
For å hente ut et element fra en array, bruker vi dets **indeks** (posisjon). Indeksering starter alltid på 0.

```javascript
console.log(fruits[0]);  // Henter ut "Eple" som er det første elementet
console.log(fruits[2]);  // Henter ut "Appelsin" som er det tredje elementet
```

### Legge til elementer i en array
For å legge til nye elementer på slutten av en array, bruker vi `push()`-metoden.

```javascript
fruits.push("Mango");  // Legger til "Mango" på slutten
console.log(fruits);  
```

### Fjerne elementer
For å fjerne det siste elementet i en array, bruker vi pop()-metoden.

```javascript
fruits.pop();  // Fjerner "Mango"
console.log(fruits);
```

### Lengden på en array
For å finne ut hvor mange elementer det er i en array, bruker vi length-egenskapen.

```javascript
console.log(fruits.length);  // Viser antall elementer i arrayen
```

---

## Oppgaver

### Oppgave 1: Primitive datatyper
Lag variabler som representerer følgende:
- Din alder som et tall
- Navnet ditt som en tekstreng
- Om du er student eller ikke som en boolean

Skriv disse variablene ut i konsollen.


### Oppgave 2: Enkle array-operasjoner
Lag en array som inneholder tre av dine favorittfrukter. Skriv ut den første og den siste frukten i arrayen.



### Oppgave 3: Legge til og fjerne elementer i en array
Bruk push() til å legge til en ny frukt til arrayen. Bruk deretter pop() til å fjerne den siste frukten. Skriv ut arrayen etter begge operasjonene.



---

Disse oppgavene gir deg en god forståelse av hvordan ulike datatyper og arrays fungerer i JavaScript. Arrays er en kraftig måte å holde styr på flere verdier på én gang, og når du kombinerer dem med de primitive datatypene, kan du lage mer komplekse og dynamiske programmer.

---
evt muligens putt inn mitt?

 <td>JavaScript; arrays???
                          <!--legg oppgave på nyttig sted
                          
                            B3 Bildegalleri
                                1. Lag et fotoalbum der du kan legge til bilder du tar i PH
                                2. Publiser nettsida på subdomenet ditt.

                        -->
                        
                        <!--   
                        lister   
                        Array<span class="bold">Oppgave</span> -sjekk staales plan
                        Listeristing  - oppgave fra staale-->
                        <!-- Bildegalleri  -->
                        <!-- Pizzasjappa  -->
                    
                    <!--JavaScript, arrays + sortere + løpe gjennom array + liten bildekarusell med setTimeout() 
                        Dette var lekse i uke 50: 
                        Finn ut hvilke fire metoder som 
                        · Tar bort bakerste tall fra en array
                        · Legger til et tall bakerst i array  -- denne har vi sett på torsdag uke 50: minArray.push(etTall);  Metoden heter push
                        · Tar bort fremste tall fra en array
                        · Legger til et tall fremst i array
                        -->
                    </td>
                    <td> <!--<a href="https://v1.scrimba.com/playlist/pnnQQfk">???? Gløer Langslets Scrimba</a> 9-10 
                        9. Vi lager en regnemaskin
                        10. Regnemaskin med flere regnearter
                    --></td>
                    
                        <td>
                            <!-- <a href="https://v1.scrimba.com/playlist/pnnQQfk"> Gløer Langslets Scrimba</a> 13-14 
                                13. Array
                                14. Array med objekter -->

                                <!-- Videre...: <a href="https://v1.scrimba.com/playlist/pnnQQfk">Gløer Langslets Scrimba</a> 15-16
                                15. Lage en enkel handleliste
                                16. Lagre varer til handleliste i et array --><br>
                                <span class="bold">Oppgave</span>: Publisere til subdomenet, og oppdater portfolio.
                        </td>
                        <td>Teori, generell: 
                            <a href="https://ndla.no/nb/r/konseptutvikling-og-programmering-im-ikm-vg1/feilsoking/7763587535">Feilsøking; syntaktiske og logiske feil</a><br>
                            <a href="https://ndla.no/nb/r/konseptutvikling-og-programmering-im-ikm-vg1/praktisk-feilsoking-av-kode/d422b72e74">Praktisk feilsøking av kode</a> 
                        </td>
                </tr>
                <!--tips til tverrfaglige oppgaver fra ndla: https://ndla.no/nb/e/konseptutvikling-og-programmering-im-ikm-vg1/tverrfaglige-prosjekter---informasjonsteknologi-og-medieproduksjon/78f09b8a17-->
                <!--hms for elev og arbeidtaker fra ndla (kanksje som tema for ei nettside de lager? knytte til biblio?) https://ndla.no/nb/e/konseptutvikling-og-programmering-im-ikm-vg1/hms-helse-miljo-og-sikkerhet/37da7df02c-->
                <!--brukerstøtte fra ndla (kan også knyttes til biblio?): https://ndla.no/nb/e/konseptutvikling-og-programmering-im-ikm-vg1/brukerstotte/61d4174f06-->
                <tr>