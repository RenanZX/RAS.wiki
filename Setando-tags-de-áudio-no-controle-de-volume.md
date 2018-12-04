Esta é uma funcionalidade adicionada que permite ao usuário utilizar uma tag de áudio como parâmetro do método ```ControlVol``` para fazer a regulagem dos níveis de volume.

```javascript
// importando bibliotecas
<script src="./bib/svm.js"></script>
<script src="./bib/ras.js"></script>

<audio src="./audios/sampleaudio.mp3" id="audio_id"></audio> //um audio qualquer, para video também funciona

<script>
var volim = 25; //valor limite de volume
var limmax = 45; //intervalo máximo que o ras irá atuar
var limmin = 10; // intervalo mínimo que o ras irá atuar

var audio = document.getElementById('audio_id');
var cvol = audio.volume;

var ras = new RAS(volim, limmin, limmax);
ras.train();
ras.ControlVolwithstream(cvol,audio);

</script>
```

Este é um exemplo bem simples, mas bem eficaz para o entendimento do funcionamento desta funcionalidade, o áudio pode ser controlado diretamente sem a necessidade de setá-lo novamente, não é uma funcionalidade tão útil, e nem se quer é recomendada que se utilize, pois ainda precisa de alguns ajustes, entretanto é uma opção para realizar a sua classificação.