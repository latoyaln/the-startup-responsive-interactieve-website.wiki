## Tasks

Nav
Header
Teams section
Footer

## Tools

Ik heb voornamelijk gebruik gemaakt van HTML en CSS. Voor het hamburger menu maak ik gebruik van JS.

## Code

### Navbar
De navbar heb ik gemaakt door gebruik te maken van een nav element

``<nav> </nav>``

Hier heb ik vervolgens een Unordered List ingezet met List items die linken naar externe sites of andere sections.

Hier heb ik ook de Triple logo aan toegevoegd

Omdat ik mij heb gefocust op mobile first heb ik een hamburger menu gemaakt.

```
@media (max-width: 1000px) {
    .menu {
        position: fixed;
        left: -100%;
        top: 5rem;
        flex-direction: column;
        background-color: #fff;
        width: 100%;
        border-radius: 10px;
        text-align: center;
        transition: 0.3s;
        box-shadow:
            0 10px 27px rgba(0, 0, 0, 0.05);
    }
    .menu.active {
        left: 0;
    }

    .menu-item {
        margin: 2.5rem 0;
    }

    .hambrgr {
        display: block;
        cursor: pointer;
    }
}
```

Het hamburger menu werkt doordat ik gebruik maak van JavaScript

```
document.addEventListener('DOMContentLoaded', function () {
    const hambrgr = document.querySelector('.hambrgr');
    const menu = document.querySelector('.menu');

    hambrgr.addEventListener('click', function () {
        menu.classList.toggle('active');
        hambrgr.classList.toggle('active');
        const isActive = menu.classList.contains('active');
        hambrgr.setAttribute('aria-expanded', isActive);
        hambrgr.setAttribute('aria-label', isActive ? 'Close Menu' : 'Open Menu');
    });
});
```

![Schermafbeelding 2024-01-14 om 10 05 06 PM](https://github.com/latoyaln/the-startup-responsive-interactieve-website/assets/76912011/df1f2028-5f85-4b73-873d-1815b68d3cc2)


### Main

In de main ben ik eerst begonnen met een header. Dit heb ik gedaan omdat ik dit terug zie op veel van de Triple pagina's.

```
         <img src="assets/images/header.jpeg" alt="triple gaming">
           <article class="hero-text">
                <p>Teams</p>
                <h1>Team IOS</h1>
           </article>  
```
![Schermafbeelding 2024-01-14 om 9 58 09 PM](https://github.com/latoyaln/the-startup-responsive-interactieve-website/assets/76912011/66611104-8f30-45e1-98a0-900e990e9e6e)

Na de header ben ik begonnen met wat tekst over het team.
Ik heb ervoor gekozen om te werken met IOS emojis als foto voor personen. Dit omdat ik aan de slag ben gegaan met de IOS teams pagina.

```
    <section class="team-section">
            <article class="team-member">
                <div class="image-container">
                    <img src="assets/images/memoji/person1.webp" alt="Person 1">
                </div>
                <p>firstName lastName</p>
                <p>role</p>
            </article>
            <article class="team-member">
                <div class="image-container">
                    <img src="assets/images/memoji/person2.webp" alt="Person 2">
                </div>
                <p>firstName lastName</p>
                <p>role</p>
            </article>
         </section>
```
![Schermafbeelding 2024-01-14 om 10 00 46 PM](https://github.com/latoyaln/the-startup-responsive-interactieve-website/assets/76912011/55b2be89-b727-47bb-b434-6a0f543ab918)


