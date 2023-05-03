# Clientside programmering

- Lærlingen kan forklare Client-Server modellen, herunder HTTP-protokollen.  
Serveren hoster det efterspurgte, klienterne efterspørg det som er på serveren, de bruger internettet til at kommunikere.
![image](https://user-images.githubusercontent.com/111432890/235898117-53791db9-497d-45aa-b27b-af455d654375.png)

- Lærlingen kan anvende grundlæggende HTML struktur og semantik.  
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    
</body>
</html>
```

- Lærlingen kan anvende lister, links, billeder samt tabeller.  
Her er et eksempel på en liste, link og billede.
```html
    <ul>
        <a href="#"><li>Punkt 1</li></a>
        <a href="#"><li>Punkt 2</li></a>
    </ul>
    <img src="profile_picture.jpg" alt="caption" width="100%" height="100vh">
```
- Lærlingen kan anvende HTML formularer.  
Her er et basisk eksempel på, hvordan et text input form kan skrives, typen kan ændres og returnere forskellige værdier baseret på "type".
```html
<form>
  <label for="fname">First name:</label><br>
  <input type="text" id="fname" name="fname" value="John"><br>
  <label for="lname">Last name:</label><br>
  <input type="text" id="lname" name="lname" value="Doe">
</form>
```
- Lærlingen kan anvende CSS selectors.  
Man bruger #<id> til id, .<class> til class, * for alle, selector attribute for at vælge en specifik type indenfor den given selector.
```css
#yt {
    color: black;
}

.box {
    border-color: blue;
}

* {
    user-select: none;
}

* code {
    user-select: all;
}
```
- Lærlingen kan anvende CSS styling til tekst, links, list og tables m.m.  
Her er et eksempel på ændring af tekst, link og list ved brug af css.
```css
* {
    color: wheat;
    font-family: 'Courier New', Courier, monospace;
    list-style-type: none;
}

* a {
    color: blue;
}
```

- Lærlingen kan anvende Box modellen.  
Google chrome har et debug tool, som viser box modellen med størrelser.
![image](https://user-images.githubusercontent.com/111432890/235896867-0ae21837-5502-432b-b46d-695b9e354767.png)

- Lærlingen kan udvikle responsive websider, evt. ved hjælp af et CSS/JavaScript framework.  
Jeg har personligt kun brugt bootstrap og fontawesome, men tailwind css skulle også være godt. Vælger man at gå dybere ind i det, kan man bruge et framework som react.