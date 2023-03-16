# Server side code
Om de verbinding op de zetten voor de server en data te fetchen van de API heb ik het volgende gedaan.
![image](https://user-images.githubusercontent.com/74552944/225769778-2d469f5a-897d-43b1-8f48-c27d7eb1fe8f.png)

# Client side code
## EJS
Ik heb voor mijn overzichtpagina een foreach loop gebruikt om te loopen door alle beschikbare methodes en voor elke methode een kaartje aan te maken op de site.
```
<section class="methods">
  <% methods.forEach((method) => { %>
  <article class="method-card">
    <section class="method-img">
    <% if (method.template && method.template.url) { %>
      <img src="<%= method.template.url %>" alt="example of <%= method.title %>">
    <% } else { %>
      <img src="/assets/placeholder.jpg" alt="coming soon">
      <% } %>
    </section>
    <section class="method-info">
      <% if (method.slug != 'studieloopbaanbegeleidingsgesprek') { %>
        <h2><%= method.title %></h2>
      <% } else { %>
        <h2>Studieloopbaanbegeleiding gesprek</h2>
      <% } %>
    </section>
  </article>
  <% }); %>
</section>
```
Doormiddel van de foreach loop in ejs syntax kan je loopen door een api. Daarvoor moet je wel open met `<%` en sluiten met `%>`

## Partials
In mijn werk heb ik gebruik gemaakt van partials. Partials zijn als het ware onderdelen van een site die je 1 keer hoeft te schrijven en dan met een simpele regel vaker terug kan laten komen. Dit zorgt er dus ook voor dat dat stukje code van de site makkelijk onderhoudbaar en aanpasbaar is.

Dit is een voorbeeld van mijn navbar die ik in een partial heb gezet
```
<nav class="navbar">
    <div class="logo"><a href="index.html"><img src="/assets/logo-vt.png" alt="logo"></a></div>
    <a href="#" class="toggle-button">
        <span class="bar"></span>
        <span class="bar"></span>
        <span class="bar"></span>
    </a>
    <div class="navbar-links">
        <ul>
            <li><a href="#">About</a></li>
            <li><a href="#">Contact</a></li>
            <li class="prof"><a href="#">
                <img src="/assets/profile-logo.png" alt="profile icon">
            </a></li>
        </ul>
    </div>
</nav>
```

Die heb ik dan terug laten komen in de index.ejs door dit stukje code: `<%- include('./partials/navbar') %>`