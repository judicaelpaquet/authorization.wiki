Pour installer ce nouveau bundle Symfony 3 qui permet de gérer la sécurité de vos applications avec des annotations, il vous suffit de faire un 

composer require "judicaelpaquet/authorization"

Ensuite, vous devez ajouter cela dans le app/config/config.yml : 

imports:
    - { resource: "../../../vendor/judicaelpaquet/authorization/Resources/config/services.yml" }