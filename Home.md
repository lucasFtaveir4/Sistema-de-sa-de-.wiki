<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Consulta de Exame</title>
  <style>
    body { font-family: Arial; text-align: center; margin-top: 100px; }
    input, button { padding: 10px; margin: 10px; border-radius: 8px; }
    .resultado { font-size: 20px; margin-top: 20px; }
  </style>
</head>
<body>
  <h1>Consulta de Exame</h1>
  <input type="text" id="cpf" placeholder="Digite seu CPF">
  <button onclick="consultar()">Consultar</button>
  <div class="resultado" id="resultado"></div>

  <script>
    // Exemplo de dados simulados
    const exames = {
      "12345678900": "Pronto",
      "11122233344": "Em análise",
      "55566677788": "Pendente"
    };

    function consultar() {
      const cpf = document.getElementById("cpf").value.trim();
      const resultado = document.getElementById("resultado");

      if (cpf === "") {
        resultado.innerText = "Digite um CPF válido!";
        return;
      }

      if (exames[cpf]) {
        resultado.innerText = `Status do exame: ${exames[cpf]}`;
      } else {
        resultado.innerText = "CPF não encontrado no sistema.";
      }
    }
  </script>
</body>
</html>
# 