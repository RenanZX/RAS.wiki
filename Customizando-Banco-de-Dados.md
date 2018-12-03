Para que você possa customizar o seu próprio banco de dados na aplicação, primeiramente é necessário deixar claro qual o formato, no caso utilizamos tuplas de arrays para representar a matriz de dados a ser classificada.

```javascript
<script>
dados = new Array(3);
dados[0] = [20,35];
dados[1] = [20,10];
dados[2] = [20,55];
</script>
```

Neste exemplo bastante trivial, podemos ver como é feita a atribuição de dados da aplicação, no caso nós deixamos o primeiro valor fixo, este valor corresponde ao <b>nível de volume limite</b> que seu arquivo de áudio/video poderá atingir, e a segunda atribuição corresponde ao <b>nível de volume aleatório</b> ao qual você poderá botar quais quer valores entre 0 e 100, podem ser colocados os valores dos volumes dos seus arquivos de audio/video dentro da sua aplicação.

```javascript
<script src="./bib/svm.js"></script>
<script src="./bib/ras.js"></script>
<script>
treino = new Array(3);
treino[0] = [20,35];
treino[1] = [20,10];
treino[2] = [20,55];

teste = new Array(3);
teste[0] = [20,45];
teste[1] = [20,15];
teste[2] = [20,18];

var ras = RAS.datasetting(treino,teste,20,10,40);
ras.train();
ras.test();
</script>
```
Neste caso são 6 dados no total, ao qual 3 foram para treinar e 3 foram para testar, através do método datasetting você consegue setar estes valores definidos para a classificação, isto foi apenas um exemplo para demonstrar a capacidade desta ferramenta, no entanto não é o recomendado, tendo em vista que o próprio construtor do RAS já gera esses dados automaticamente, e aleatoriamente.
