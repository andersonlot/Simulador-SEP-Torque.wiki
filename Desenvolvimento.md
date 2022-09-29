## Criação das Classes

Inicialmente foram criadas as classes para representação das massas girantes que vamos passar a chamar de Gears para facilitar. Inicialmente foram pensadas 3 classes que estão alocadas no arquivo [functions.js](https://github.com/andersonlot/Simulador-SEP-Torque/blob/main/functions.js):

- Gerador : Uma classe para definir a massa que terá controle de torque, funcionando como um motor.
- Barramento : Uma classe para definir a massa que não irá nem injetar nem consumir energia.
- Carga : Uma classe para definir a massa que terá controle da energia dissipada do sistema.

---

### Classe Gerador

Essa classe exige dois argumentos no método *constructor*, que será a posição X e a posição Y desse objeto no plano. 

Um gerador necessita de dois componentes a serem simulados através da **engine** da Matter.js, que seria o **corpo**, chamado de *.body* e o ponto de fixação, chamado de *.pontoFixo*. 

Ao ser criado, essa classe irá criar os dois elementos e adicionar, através da função *.addWorld*, ao **world** da Matter.js, o que permite ser simulado pela **engine**.

Através da variável *.torque* é possível controlar o torque aplicado a esse objeto, fazendo com que ele se comporte como um gerador no sistema.

---

### Classe Barramento

Essa classe também exige dois argumentos no método *constructor*, que será a posição X e a posição Y desse objeto no plano. 

Um barramento também necessita de dois componentes a serem simulados através da **engine** da Matter.js, que seria o **corpo**, chamado de *.body* e o ponto de fixação, chamado de *.pontoFixo*. 

Por serem praticamente o mesmo tipo de objeto, salvo algumas diferenças, poderemos definir apenas uma classe pai e posteriormente definir as classes filhas para poupar repetição de código.

Da mesma forma que a classe Gerador, ao ser criado um objeto do tipo Barramento, serão criados dois elementos e adicionar, através da função *.addWorld*, ao **world** da Matter.js, o que permite ser simulado pela **engine**.

---

### Classe Carga

Essa classe é exatamente igual à classe Barramento, com o adicional de poder ser definidas as perdas de energia para representar uma carga no sistema. 

---