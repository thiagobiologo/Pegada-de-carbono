<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculadora de Pegada de Carbono em Grupo</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; background-color: #f0f8ff; }
        h1 { color: #2e8b57; text-align: center; }
        .member { border: 1px solid #ccc; padding: 10px; margin-bottom: 10px; background-color: #fff; }
        .question { margin-bottom: 10px; }
        input { margin-left: 10px; width: 100px; }
        button { background-color: #2e8b57; color: white; padding: 10px; border: none; cursor: pointer; margin: 5px; }
        button:hover { background-color: #228b22; }
        #result { margin-top: 20px; font-size: 18px; font-weight: bold; color: #ff4500; }
        #members { margin-bottom: 20px; }
    </style>
</head>
<body>
    <h1>Calculadora de Pegada de Carbono em Grupo</h1>
    <p>Trabalhem em grupo! Cada membro responde perguntas baseadas na idade. No final, calculamos a pegada total do grupo (em kg de CO₂ por ano) e classificamos o impacto.</p>
    
    <div id="members">
        <!-- Membros serão adicionados aqui dinamicamente -->
    </div>
    
    <button onclick="adicionarMembro()">Adicionar Membro do Grupo</button>
    <button onclick="calcularPegadaGrupo()">Calcular Pegada do Grupo</button>
    
    <div id="result"></div>
    
    <script>
        let membros = [];
        let memberCount = 0;
        
        function adicionarMembro() {
            memberCount++;
            const memberDiv = document.createElement('div');
            memberDiv.className = 'member';
            memberDiv.id = `member-${memberCount}`;
            memberDiv.innerHTML = `
                <h3>Membro ${memberCount}</h3>
                <div class="question">
                    <label>Nome do Estudante:</label>
                    <input type="text" id="nome-${memberCount}" placeholder="Ex.: João Silva">
                </div>
                <div class="question">
                    <label>Idade:</label>
                    <input type="number" id="idade-${memberCount}" min="1" max="100" value="10">
                </div>
                <div id="perguntas-${memberCount}">
                    <!-- Perguntas serão adicionadas dinamicamente com base na idade -->
                </div>
            `;
            document.getElementById('members').appendChild(memberDiv);
            atualizarPerguntas(memberCount);
        }
        
        function atualizarPerguntas(id) {
            const idade = parseInt(document.getElementById(`idade-${id}`).value) || 0;
            const perguntasDiv = document.getElementById(`perguntas-${id}`);
            perguntasDiv.innerHTML = ''; // Limpar perguntas anteriores
            
            // Perguntas comuns
            perguntasDiv.innerHTML += `
                <div class="question">
                    <label>Quantas refeições com carne vermelha você come por semana? (Ex.: 3)</label>
                    <input type="number" id="carne-${id}" min="0" value="0">
                </div>
                <div class="question">
                    <label>Quantos kg de lixo você produz por semana? (Ex.: 5)</label>
                    <input type="number" id="lixo-${id}" min="0" value="0">
                </div>
                <div class="question">
                    <label>Quantos km você usa ônibus por semana? (Ex.: 20)</label>
                    <input type="number" id="onibus-${id}" min="0" value="0">
                </div>
            `;
            
            if (idade < 12) {
                // Perguntas para crianças
                perguntasDiv.innerHTML += `
                    <div class="question">
                        <label>Quantos km você vai à escola por semana (a pé/bicicleta/carro)? (Ex.: 10)</label>
                        <input type="number" id="escola-${id}" min="0" value="0">
                    </div>
                    <div class="question">
                        <label>Quantas horas por semana você usa brinquedos elétricos ou TV? (Ex.: 5)</label>
                        <input type="number" id="brinquedos-${id}" min="0" value="0">
                    </div>
                `;
            } else if (idade >= 12 && idade <= 18) {
                // Perguntas para adolescentes
                perguntasDiv.innerHTML += `
                    <div class="question">
                        <label>Quantos km você dirige por semana em carro? (Ex.: 20)</label>
                        <input type="number" id="carro-${id}" min="0" value="0">
                    </div>
                    <div class="question">
                        <label>Quantas horas por semana você usa celular/redes sociais? (Ex.: 10)</label>
                        <input type="number" id="celular-${id}" min="0" value="0">
                    </div>
                    <div class="question">
                        <label>Quantas compras online você faz por mês? (Ex.: 5)</label>
                        <input type="number" id="compras-${id}" min="0" value="0">
                    </div>
                `;
            } else {
                // Perguntas para adultos
                perguntasDiv.innerHTML += `
                    <div class="question">
                        <label>Quantos km você dirige por semana em carro? (Ex.: 50)</label>
                        <input type="number" id="carro-${id}" min="0" value="0">
                    </div>
                    <div class="question">
                        <label>Quantas horas por semana você voa em avião? (Ex.: 2)</label>
                        <input type="number" id="aviao-${id}" min="0" value="0">
                    </div>
                    <div class="question">
                        <label>Quantos kWh de eletricidade você consome por mês em casa? (Ex.: 200)</label>
                        <input type="number" id="energia-${id}" min="0" value="0">
                    </div>
                `;
            }
        }
        
        // Atualizar perguntas quando idade muda
        document.addEventListener('input', function(e) {
            if (e.target.id.startsWith('idade-')) {
                const id = e.target.id.split('-')[1];
                atualizarPerguntas(id);
            }
        });
        
        function calcularPegadaGrupo() {
            let totalGrupo = 0;
            let detalhes = '';
            
            for (let i = 1; i <= memberCount; i++) {
                const nome = document.getElementById(`nome-${i}`).value || `Membro ${i}`;
                const idade = parseInt(document.getElementById(`idade-${i}`).value) || 0;
                const carne = parseFloat(document.getElementById(`carne-${i}`).value) || 0;
                const lixo = parseFloat(document.getElementById(`lixo-${i}`).value) || 0;
                const onibus = parseFloat(document.getElementById(`onibus-${i}`).value) || 0;
                
                let emissao = 0;
                let detalhesMembro = `${nome} (Idade ${idade}): `;
                
                // Fatores comuns
                const fatorCarne = 2.5; // kg CO₂ por refeição
                const fatorLixo = 0.5; // kg CO₂ por kg
                const fatorOnibus = 0.05; // kg CO₂ por km (mais eficiente que carro)
                
                emissao += carne * 52 * fatorCarne;
                emissao += lixo * 52 * fatorLixo;
                emissao += onibus * 52 * fatorOnibus;
                detalhesMembro += `Carne: ${(carne * 52 * fatorCarne).toFixed(2)} kg, Lixo: ${(lixo * 52 * fatorLixo).toFixed(2)} kg, Ônibus: ${(onibus * 52 * fatorOnibus).toFixed(2)} kg`;
                
                if (idade < 12) {
                    const escola = parseFloat(document.getElementById(`escola-${i}`).value) || 0;
                    const brinquedos = parseFloat(document.getElementById(`brinquedos-${i}`).value) || 0;
                    const fatorEscola = 0.1; // kg CO₂ por km (transporte familiar)
                    const fatorBrinquedos = 0.05; // kg CO₂ por hora (energia)
                    emissao += escola * 52 * fatorEscola;
                    emissao += brinquedos * 52 * fatorBrinquedos;
                    detalhesMembro += `, Escola: ${(escola * 52 * fatorEscola).toFixed(2)} kg, Brinquedos: ${(brinquedos * 52 * fatorBrinquedos).toFixed(2)} kg`;
                } else if (idade >= 12 && idade <= 18) {
                    const carro = parseFloat(document.getElementById(`carro-${i}`).value) || 0;
                    const celular = parseFloat(document.getElementById(`celular-${i}`).value) || 0;
                    const compras = parseFloat(document.getElementById(`compras-${i}`).value) || 0;
                    const fatorCarro = 0.2; // kg CO₂ por km
                    const fatorCelular = 0.01; // kg CO₂ por hora (data centers)
                    const fatorCompras = 0.5; // kg CO₂ por compra (transporte)
                    emissao += carro * 52 * fatorCarro;
                    emissao += celular * 52 * fatorCelular;
                    emissao += compras * 12 * fatorCompras;
                    detalhesMembro += `, Carro: ${(carro * 52 * fatorCarro).toFixed(2)} kg, Celular: ${(celular * 52 * fatorCelular).toFixed(2)} kg, Compras: ${(compras * 12 * fatorCompras).toFixed(2)} kg`;
                } else {
                    const carro = parseFloat(document.getElementById(`carro-${i}`).value) || 0;
                    const aviao = parseFloat(document.getElementById(`aviao-${i}`).value) || 0;
                    const energia = parseFloat(document.getElementById(`energia-${i}`).value) || 0;
                    const fatorCarro = 0.2; // kg CO₂ por km
                    const fatorAviao = 0.25; // kg CO₂ por hora
                    const fatorEnergia = 0.4; // kg CO₂ por kWh
                    emissao += carro * 52 * fatorCarro;
                    emissao += aviao * 52 * fatorAviao;
                    emissao += energia * 12 * fatorEnergia;
                    detalhesMembro += `, Carro: ${(carro * 52 * fatorCarro).toFixed(2)} kg, Avião: ${(aviao * 52 * fatorAviao).toFixed(2)} kg, Energia: ${(energia * 12 * fatorEnergia).toFixed(2)} kg`;
                }
                
                totalGrupo += emissao;
                detalhes += detalhesMembro + ` = <strong>${emissao.toFixed(2)} kg</strong><br>`;
            }
            
            // Classificação baseada no total
            let classificacao = '';
            if (totalGrupo < 1000) {
                classificacao = 'Muito Pouco (baixo impacto ambiental - parabéns por hábitos sustentáveis!)';
            } else if (totalGrupo >= 1000 && totalGrupo <= 5000) {
                classificacao = 'Moderado (consumo típico - há espaço para melhorias, como reduzir viagens ou energia)';
            } else {
                classificacao = 'Alto (alto impacto - considere mudanças grandes, como dieta vegetariana ou transporte público)';
            }
            
            document.getElementById('result').innerHTML = 
                `Pegada total do grupo: <strong>${totalGrupo.toFixed(2)} kg de CO₂ por ano</strong>.<br>
                Classificação: <strong>${classificacao}</strong><br><br>
                Detalhes por membro:<br>${detalhes}<br>
                <em>Dica: Discutam como reduzir emissões coletivamente, como compartilhar caronas ou usar menos energia!</em>`;
        }
    </script>
</body>
</html>
