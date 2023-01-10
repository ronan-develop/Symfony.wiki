# Le container de services

Le travail du container de service, c'est de préparer des outils pour les rendre facilement et rapidement disponibles à l'utilisation.

On peut connaitre tous ces services avec la commande :

```bash
symfony console debug::autowiring
```

Les services présents dans cette longue liste, sont passés par `référence` afin de ne pas compromettre les performances.
Considérons quand même pour la suite qu'ils sont injecté dans le Container de Services.

Un Controller, peut recevoir grâce au `type-hinting` n'importe lequel de ces services, car il est associé à une route (orientation de la requête).
```php
#[Route('/', name: 'homepage')]
NomDeMonController(Service $service)
{
 ...
}
```
Cette `"magie"` est rendue possible, en partie grâce à plusieurs fichiers:

![image](https://user-images.githubusercontent.com/118799163/211513438-38dd029b-4910-4b63-933c-c18caeed0801.png)

`config/bundles.php`, lui s'occupe d'injecter dans le container de services, tous les `bundles` du framework grâce au composant
`Symfony Flex`. Rien d'autre à faire !

![image](https://user-images.githubusercontent.com/118799163/211514157-9ab0d1d3-e182-4222-b553-f1de91cd0118.png)

`config/services.yaml` quand à lui, permet de paramétrer un peu plus en profondeur.

```yaml
parameters:

services:
    # default configuration for services in *this* file
    _defaults:
        autowire: true      # Automatically injects dependencies in your services.
        autoconfigure: true # Automatically registers your services as commands, event subscribers, etc.

    # makes classes in src/ available to be used as services
    # this creates a service per class whose id is the fully-qualified class name
    App\:
        resource: '../src/'
        exclude:
            - '../src/DependencyInjection/'
            - '../src/Entity/'
            - '../src/Kernel.php'
```
A noter, avec cette configuration l'ensemble du dossier `/src` est automatiquement injecté.

il faut préciser les sous-dossiers à exclure, ici 3, `/src/DependencyInjection/`,
`/src/Entity/`, `/src/Kernel.php`.

La clef autowiring ayant pour valeur true, cela va ainsi permettre d'aller 'piocher' rapidement dans le
container de service le service souhaité.

Exemple: Une classe à besoin d'un service

```php
namespace App\Service;

use App\Util\Service;

class JaiBesoinDunService
{
    private $transformer;

    public function __construct(Service $transformer)
    {
        $this->transformer = $transformer;
    }

    public function faireQuelqueChose($s): void
    {
        $serviceRendu= $this->transformer->operate($s);
    }
}
```

```php
namespace App\Util;

class Service
{
    public function operate(string $s): string
    {
        return (string)$s;
    }
}
```

Avec la configuration par défaut les deux classes sont automatiquement
enregistrées en tant que services et configurées pour être câblées automatiquement .
On peut donc les utiliser sans aucune configuration.

Il est aussi possible les déclarer dans `services.yaml` mais c'est redondant:

```yaml
services:
    _defaults:
        autowire: true
        autoconfigure: true
    # ...

    App\Service\JaiBesoinDunService:
        autowire: true

    App\Util\Service:
        autowire: true
```
Toutefois injecter des services dans le container de cette méthode est envisageable.

Explications:
recherche un service dont `id` correspond exactement au `type-hinting` (passage par référence).

Si l'on souhaite aller plus loin il est possible de créer des alias, par exemple l'id n'est
pas un nom de classe.

```yaml
# config/services.yaml
services:
    # ...

    # the id is not a class, so it won't be used for autowiring
    app.service.transformer:
        class: App\Util\Service
        # ...

    # but this fixes it!
    # the ``app.service.transformer`` service will be injected when
    # an ``App\Util\Service`` type-hint is detected
    App\Util\Service: '@app.service.transformer'
```

>  Les alias sont utilisés par les bundles principaux pour permettre
> aux services d'être auto-câblés. Par exemple, MonologBundle crée
> un service dont l'id est logger. Mais il ajoute également un 
> alias : Psr\Log\LoggerInterfacequi pointe vers le loggerservice. 
> C'est pourquoi les arguments avec indication de type Psr\Log\LoggerInterfacepeuvent
> être câblés automatiquement.

Il est possible d'aller [encore plus loin](https://symfony.com/doc/current/service_container/autowiring.html#working-with-interfaces)
par exemple pour travailler avec des interfaces, mais ce n'est plus un principe de base.



