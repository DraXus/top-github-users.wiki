# Usuarios de GitHub más activos ([http://git.io/grx-top-gh](http://git.io/grx-top-gh))

Cuenta las contribuciones a los repos públicos (issues, pull requests y commits de repos públicos) en GitHub.com desde  **Sat, 14 Jun 2014 17:13:20 GMT** hasta **Sun, 14 Jun 2015 17:13:20 GMT**.

Si llega a 1000, lo cortamos ahí. Por lo pronto no hay peligro. Sorting algo in pseudocode:

```coffeescript
githubUsers
  .filter((user) -> user.followers > 1)
  .sortBy('contributions')
  .slice(0, 256)
```

Hecho usando el API de GitHub.com ([datos en otro directorio](https://github.com/JJ/top-github-users-data/tree/master/data), [script](https://github.com/JJ/top-github-users)) adaptado de [@paulmillr](https://github.com/paulmillr) con contribuciones de [@lifesinger](https://github.com/lifesinger) y adaptación de [JJ](http://jj.github.io). Actualizado de vez en cuando.

<table cellspacing="0"><thead>
<th scope="col">#</th>
<th scope="col">User</th>
<th scope="col">Contribs</th>
<th scope="col">Language</th>
<th scope="col">Location</th>
<th scope="col" width="30"></th>
</thead><tbody>
<tr>  <th scope="row">#1</th>  <td><a href="https://github.com/ScottIsAFool">ScottIsAFool</a> (Scott Lovegrove)</td>  <td>981</td>  <td>C#</td>  <td>Poole, UK</td>  <td><img width="30" height="30" src="https://avatars2.githubusercontent.com/u/1658896?v=3&s=400"></td></tr>
<tr>  <th scope="row">#2</th>  <td><a href="https://github.com/scruffyfox">scruffyfox</a> (Callum Taylor)</td>  <td>517</td>  <td>Java</td>  <td>Poole</td>  <td><img width="30" height="30" src="https://avatars0.githubusercontent.com/u/1050665?v=3&s=400"></td></tr>
<tr>  <th scope="row">#3</th>  <td><a href="https://github.com/4lejandrito">4lejandrito</a> (Alejandro Tardín)</td>  <td>446</td>  <td>JavaScript</td>  <td>Poole, UK</td>  <td><img width="30" height="30" src="https://avatars3.githubusercontent.com/u/1937354?v=3&s=400"></td></tr>
<tr>  <th scope="row">#4</th>  <td><a href="https://github.com/dave1010">dave1010</a> (Dave Hulbert)</td>  <td>123</td>  <td>PHP</td>  <td>Poole, Bournemouth, UK</td>  <td><img width="30" height="30" src="https://avatars0.githubusercontent.com/u/50682?v=3&s=400"></td></tr>
<tr>  <th scope="row">#5</th>  <td><a href="https://github.com/TheRyanHowell">TheRyanHowell</a> (Ryan Howell)</td>  <td>116</td>  <td>Ruby</td>  <td>Poole, Dorset, United Kingdom</td>  <td><img width="30" height="30" src="https://avatars0.githubusercontent.com/u/5139414?v=3&s=400"></td></tr>
<tr>  <th scope="row">#6</th>  <td><a href="https://github.com/darkliquid">darkliquid</a> (Andrew Montgomery-Hurrell)</td>  <td>69</td>  <td>JavaScript</td>  <td>Poole, Dorset, UK</td>  <td><img width="30" height="30" src="https://avatars2.githubusercontent.com/u/31256?v=3&s=400"></td></tr>
<tr>  <th scope="row">#7</th>  <td><a href="https://github.com/markwillis82">markwillis82</a> (Mark Willis)</td>  <td>58</td>  <td>JavaScript</td>  <td>Poole, United Kingdon</td>  <td><img width="30" height="30" src="https://avatars1.githubusercontent.com/u/388159?v=3&s=400"></td></tr>
<tr>  <th scope="row">#8</th>  <td><a href="https://github.com/lsdriscoll">lsdriscoll</a> (Lee Driscoll)</td>  <td>49</td>  <td>JavaScript</td>  <td>Poole, UK</td>  <td><img width="30" height="30" src="https://avatars2.githubusercontent.com/u/738492?v=3&s=400"></td></tr>
<tr>  <th scope="row">#9</th>  <td><a href="https://github.com/soundsarenoisy">soundsarenoisy</a> (Dan)</td>  <td>44</td>  <td>Python</td>  <td>Poole</td>  <td><img width="30" height="30" src="https://avatars2.githubusercontent.com/u/1474540?v=3&s=400"></td></tr>
<tr>  <th scope="row">#10</th>  <td><a href="https://github.com/osburn-sharp">osburn-sharp</a> (Robert Sharp)</td>  <td>22</td>  <td>Ruby</td>  <td>Poole, UK</td>  <td><img width="30" height="30" src="https://avatars3.githubusercontent.com/u/325710?v=3&s=400"></td></tr>
<tr>  <th scope="row">#11</th>  <td><a href="https://github.com/failys">failys</a> (Shamal Faily)</td>  <td>21</td>  <td>Python</td>  <td>Poole, UK</td>  <td><img width="30" height="30" src="https://avatars1.githubusercontent.com/u/1562162?v=3&s=400"></td></tr>
<tr>  <th scope="row">#12</th>  <td><a href="https://github.com/jscruz">jscruz</a> (Jorge Cruz-Lambert)</td>  <td>20</td>  <td>Shell</td>  <td>Poole, UK</td>  <td><img width="30" height="30" src="https://avatars2.githubusercontent.com/u/1513010?v=3&s=400"></td></tr>
<tr>  <th scope="row">#13</th>  <td><a href="https://github.com/nazwa">nazwa</a></td>  <td>18</td>  <td>PHP</td>  <td>Poole</td>  <td><img width="30" height="30" src="https://avatars0.githubusercontent.com/u/4353913?v=3&s=400"></td></tr>
<tr>  <th scope="row">#14</th>  <td><a href="https://github.com/JPKing10">JPKing10</a> (James Phillips King)</td>  <td>13</td>  <td>C++</td>  <td>Poole, Dorset, UK.</td>  <td><img width="30" height="30" src="https://avatars1.githubusercontent.com/u/671966?v=3&s=400"></td></tr>
<tr>  <th scope="row">#15</th>  <td><a href="https://github.com/fetimo">fetimo</a> (Tim)</td>  <td>8</td>  <td>JavaScript</td>  <td>Poole</td>  <td><img width="30" height="30" src="https://avatars2.githubusercontent.com/u/596629?v=3&s=400"></td></tr>
<tr>  <th scope="row">#16</th>  <td><a href="https://github.com/AshleyPinner">AshleyPinner</a> (Ashley Pinner)</td>  <td>4</td>  <td>PHP</td>  <td>Poole, United Kingdom</td>  <td><img width="30" height="30" src="https://avatars0.githubusercontent.com/u/6331215?v=3&s=400"></td></tr>
<tr>  <th scope="row">#17</th>  <td><a href="https://github.com/MDendura">MDendura</a> (Matt Dendura)</td>  <td>4</td>  <td>JavaScript</td>  <td>Ferndown, Poole</td>  <td><img width="30" height="30" src="https://avatars1.githubusercontent.com/u/917692?v=3&s=400"></td></tr>
<tr>  <th scope="row">#18</th>  <td><a href="https://github.com/g3radio">g3radio</a> (G3 Radio)</td>  <td>1</td>  <td>JavaScript</td>  <td>Poole, UK</td>  <td><img width="30" height="30" src="https://avatars2.githubusercontent.com/u/1620989?v=3&s=400"></td></tr>
<tr>  <th scope="row">#19</th>  <td><a href="https://github.com/lukefowell">lukefowell</a> (Luke Fowell)</td>  <td>1</td>  <td>PHP and JavaScript</td>  <td>Poole</td>  <td><img width="30" height="30" src="https://avatars2.githubusercontent.com/u/527154?v=3&s=400"></td></tr>
<tr>  <th scope="row">#20</th>  <td><a href="https://github.com/davedupplaw">davedupplaw</a> (Dave Dupplaw)</td>  <td>1</td>  <td>CSS and JavaScript</td>  <td>Poole, UK</td>  <td><img width="30" height="30" src="https://avatars3.githubusercontent.com/u/5020320?v=3&s=400"></td></tr>
</tbody></table>

## Top 10 users from this list by other metrics:

* **Followers:** [ScottIsAFool](https://github.com/ScottIsAFool) (0.037k), [scruffyfox](https://github.com/scruffyfox) (0.029k), [dave1010](https://github.com/dave1010) (0.028k), [fetimo](https://github.com/fetimo) (0.02k), [darkliquid](https://github.com/darkliquid) (0.009k), [4lejandrito](https://github.com/4lejandrito) (0.008k), [jscruz](https://github.com/jscruz) (0.008k), [failys](https://github.com/failys) (0.006k), [markwillis82](https://github.com/markwillis82) (0.006k), [TheRyanHowell](https://github.com/TheRyanHowell) (0.005k), [lsdriscoll](https://github.com/lsdriscoll) (0.004k), [MDendura](https://github.com/MDendura) (0.004k), [osburn-sharp](https://github.com/osburn-sharp) (0.003k), [AshleyPinner](https://github.com/AshleyPinner) (0.003k), [JPKing10](https://github.com/JPKing10) (0.002k)
* **Current contributions streak:** [failys](https://github.com/failys) (0), [ScottIsAFool](https://github.com/ScottIsAFool) (0), [4lejandrito](https://github.com/4lejandrito) (0), [dave1010](https://github.com/dave1010) (0), [TheRyanHowell](https://github.com/TheRyanHowell) (0), [darkliquid](https://github.com/darkliquid) (0), [markwillis82](https://github.com/markwillis82) (0), [lsdriscoll](https://github.com/lsdriscoll) (0), [soundsarenoisy](https://github.com/soundsarenoisy) (0), [osburn-sharp](https://github.com/osburn-sharp) (0), [scruffyfox](https://github.com/scruffyfox) (0), [jscruz](https://github.com/jscruz) (0), [nazwa](https://github.com/nazwa) (0), [JPKing10](https://github.com/JPKing10) (0), [fetimo](https://github.com/fetimo) (0)
* **Organisations:** [dave1010](https://github.com/dave1010) (4), [failys](https://github.com/failys) (1), [scruffyfox](https://github.com/scruffyfox) (1), [ScottIsAFool](https://github.com/ScottIsAFool) (1), [markwillis82](https://github.com/markwillis82) (1), [darkliquid](https://github.com/darkliquid) (1), [JPKing10](https://github.com/JPKing10) (0), [TheRyanHowell](https://github.com/TheRyanHowell) (0), [soundsarenoisy](https://github.com/soundsarenoisy) (0), [osburn-sharp](https://github.com/osburn-sharp) (0), [4lejandrito](https://github.com/4lejandrito) (0), [jscruz](https://github.com/jscruz) (0), [nazwa](https://github.com/nazwa) (0), [lsdriscoll](https://github.com/lsdriscoll) (0), [fetimo](https://github.com/fetimo) (0)