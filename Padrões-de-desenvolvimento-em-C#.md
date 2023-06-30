Padrões de desenvolvimento em C#
[Dofactory](https://www.dofactory.com/csharp-coding-standards)

Padrões de nome dos endpoints das APIs
	

Exemplo do BrandsController do Dispo.
Ajustado de:


Para:


Padrões de Exceções

Quando criar uma exceção customizada?
As exceções customizadas permitem que o desenvolvedor possa tratar de diferentes maneiras os erros das rotinas.

![image](https://github.com/Dispo-Empresa/Dispo-Service/assets/70355394/c0336493-fb1c-476f-ab2c-b33c6e4a1316)

Caso a rotina em si precise tratar de diferentes maneiras, diferentes exceções, criar várias exceções é uma coisa válida. Caso a rotina dispare diferentes exceções porém possuem um mesmo tratamento para todas é necessário repensar se a exceção que será criada é realmente necessária.
Um exemplo de uma exceção customizada que utilizamos é no AuthController:

![image](https://github.com/Dispo-Empresa/Dispo-Service/assets/70355394/48d4423c-885d-4c8e-89b1-87dd334d10d8)
