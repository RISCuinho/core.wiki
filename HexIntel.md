O arquivo HEX Intel é um arquivo no formato ASCII com linhas de texto que obedece o formato Intel de arquivos HEX. Cada linha é um em arquivo Intel HEX contem um registro HEX. Estes registros são feitos de números hexadecimais que representam código de linguagem de máquina e/ou dados. arquivos Intel Hex são normalmente para transferir programas e dados que devem ser gravados em ROM ou EPROM. Muitos programadores EPROM ou emuladores podem usar este formato de arquivo.

# O formato

Um arquivo Hex Intel é composto de um certo número de registro HEX. Cada registro é feito de 5 campos exatos que são arranjados na seguinte forma:

```
:llaaaatt[dd...]cc
```

Cada grupo de letras corresponde a um campo diferente, e cada letra representa um digital hexadecimal simples. Cada campo é composto de pelo menos dois digitos hexadecimais de comprimento construindo assim um byte como descrito abaixo:

| Campo | Descrição |
| ----- | --------- |
|   :   | são os "dois pontos" que iniciam cada registro HEX Intel. |
|  ll   | é o comprimento do registro em bytes do campo `dd`. |
| aaaa  | é o endereço que representa o inicio do dado subsequênte no campo. |
|  tt   | é o campo que representa o típo de registro HEX, que pode ser um dos seguintes: |
|       | 00 - data record |
|       | 01 - end-of-file record |
|       | 02 - extended segment address record |
|       | 04 - extended linear address record |
|       | 05 - start linear address record (MDK-ARM only) |
|  dd   | é o campo de dados propriamente que presenta  um byte dado. um registro pode ter multíplos bytes. O número de bytes de dados na ordem de registo devem bater com o número especificado no campo `ll` |
|  cc   | é o campo de checksum que representa o verificador do registro. O verificador é calculado pela soma de módulos de 256 valores em pares hexadecimal, e então tirando o complemento de dois.

## Registro de dados

O arquivo Hex Intel é feito de um certo número de registros de dados que são terminados com "retorno de carro e um salto de linha" (Carriage Return e linefeed). Registros de dados aparecem como a seguir:

```
:10246200464C5549442050524F46494C4500464C33
```

Este registro é decodificado da seguinte forma:

```
:10246200464C5549442050524F46494C4500464C33
| |   | |                                 | 
| |   | |                                CC->Checksum
| |   | |                         
| |   |DD->Data
| |   | 
| |   |TT->Record Type
| |   |
| |AAAA->Address
| |   
|LL->Record Length
|
:->Colon
```

Onde:

* 10 é o número de bytes de dados no registro.
* 2462 é o endereõ onde o dado está alocado na memória.
* 00 é o tipo de registro do tipo 00(um registro do tipo dado).
* 464C...464C é o dado própriamente.
* 33 é o par de digito verificador.

## Fontes:

* https://www.keil.com/support/docs/1584/
* https://en.wikipedia.org/wiki/Intel_HEX
