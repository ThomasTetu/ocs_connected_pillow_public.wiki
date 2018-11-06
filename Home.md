# Oreiller connecté
## Oreiller moniteur du sommeil, réveil et berceuse
Avec l'oreiller connecté, surveillez votre sommeil, évitez les ronflements et fini les pannes d'oreiller ! Mais ce n'est pas tout, bénéficiez également d'une berceuse-veilleuse, et d'une enceinte personnelle pour votre télévision connectée ou écouter de la musique, le tout habilement déguisé dans un oreiller confortable.

## Membres du projet
| Prénom et Nom          | Adresse e-mail                 |
|------------------------|--------------------------------|
| Luong-Thi-Bien BOSSUYT | luongthibien.bossuyt@gmail.com |
| Blanche FAIVRE         | blanche.faivre@laposte.net     |
| Elliot KAUFFMANN       | elliot.kauffmann@etu.unice.fr  |
| Thomas TÊTU            | thomas.tetu@etu.unice.fr       |

## Menu
* [Utilisateurs potentiels](https://github.com/ltb-bossuyt/ocs-coussin-connecte/wiki/Utilisateurs-potentiels)
* [Scénarios](https://github.com/ltb-bossuyt/ocs-coussin-connecte/wiki/Sc%C3%A9narios-d'utilisation)
* [Description de l'objet](https://github.com/ltb-bossuyt/ocs-coussin-connecte/wiki/Description-de-l'objet)
* [Description infrastructurelle](https://github.com/ltb-bossuyt/ocs-coussin-connecte/wiki/Description-infrastructurelle)
* [Description logiciel embarqué](https://github.com/ltb-bossuyt/ocs-coussin-connecte/wiki/Description-logiciel-embarqu%C3%A9)
// var b1 = msg.payload[0];
var b1 = msg.payload[0];
var b2 = msg.payload[1];
var b3 = msg.payload[2];
var b4 = msg.payload[3];
var b5 = msg.payload[4];
var b6 = msg.payload[5];

var x = (b2 * 256) + b1;
if (b2 > 128)
    x = 65535 - x;
var y = (b4 * 256) + b3;
if (b4 > 128)
    y = 65535 - y;
var z = (b6 * 256) + b5;
if (b6 > 128)
    z = 65535 - z;

return {payload: [Math.round(x * 0.004), Math.round(y * 0.004), Math.round(z * 0.004)]};
// var b1 = msg.payload[0];
var b1 = msg.payload[1];
var b2 = msg.payload[2];

var tmp = (b1 * 256) + b2;
var tmp2 = (tmp / 4);
var temperature = (tmp / 32 ) - 50 ;


return {payload: temperature};


// var b1 = msg.payload[0];
var b1 = msg.payload[1];
var b2 = msg.payload[2];

var tmp = (b1 * 256) + b2;
//var tmp2 = (tmp / 4);
var deg = (tmp / 256 ) - 24 ;


return {payload: deg};