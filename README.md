<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Agendamento de Terapias</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f6f8;
      padding: 20px;
    }
    .container {
      max-width: 750px;
      background: #ffffff;
      padding: 25px;
      margin: auto;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }
    h2, h3 {
      text-align: center;
    }
    label {
      font-weight: bold;
      margin-top: 15px;
      display: block;
    }
    input, button {
      width: 100%;
      padding: 10px;
      margin-top: 6px;
      border-radius: 5px;
      border: 1px solid #ccc;
    }
    button {
      margin-top: 25px;
      background-color: #007bff;
      color: white;
      font-size: 16px;
      border: none;
      cursor: pointer;
    }
    button:hover {
      background-color: #0056b3;
    }
    small {
      color: #555;
    }
    .consent {
      margin-top: 20px;
      font-size: 14px;
    }
  </style>
</head>
<body>

<div class="container">
  <h2>Formulário de Agendamento de Terapias</h2>

  <form action="https://formsubmit.co/acolherneuro.ipatinga@doutoragora.com.br" method="POST" enctype="multipart/form-data">

    <!-- Configurações FormSubmit -->
    <input type="hidden" name="_subject" value="Novo Agendamento de Terapias">
    <input type="hidden" name="_template" value="table">
    <input type="hidden" name="_captcha" value="false">
    <input type="hidden" name="_next" value="https://gvd1908.github.io/agendamento-terapias/obrigado.html">

    <h3>Dados do Paciente</h3>

    <label>Nome do paciente *</label>
    <input type="text" name="Nome do Paciente" required>

    <label>Data de nascimento *</label>
    <input type="date" id="dataNascimento" name="Data de Nascimento" required>

    <label>CPF *</label>
    <input type="text" name="CPF" required>

    <label>Nº da carteirinha do beneficiário *</label>
    <input type="text" name="Carteirinha do Beneficiário" required>

    <h3>Dados do Responsável</h3>

    <label>Nome do responsável *</label>
    <input type="text" name="Nome do Responsável" required>
	<label>CPF *</label>
    <input type="text" name="CPF" required>

    <label>Telefone *</label>
    <input type="tel" name="Telefone" required>

    <label>E-mail do responsável *</label>
    <input type="email" name="Email do Responsável" required>

    <label>Endereço *</label>
    <input type="text" name="Endereço" required>

    <label>CEP *</label>
    <input type="text" name="CEP" required>

    <label>Laudo Médico *</label>
    <input type="file" id="laudo" name="Laudo Médico" accept=".pdf,.jpg,.png" required>
    <small>Tamanho máximo permitido: 5 MB</small>

    <div class="consent">
      <input type="checkbox" required>
      Declaro que as informações acima são verdadeiras e autorizo o uso dos dados fornecidos exclusivamente para fins de agendamento e atendimento terapêutico, conforme a Lei Geral de Proteção de Dados (LGPD).
    </div>

    <button type="submit">Enviar Agendamento</button>
  </form>
</div>

<script>
  // Validação de idade (0 a 17 anos)
  document.querySelector('form').addEventListener('submit', function(event) {
    const nascimento = new Date(document.getElementById('dataNascimento').value);
    const hoje = new Date();
    let idade = hoje.getFullYear() - nascimento.getFullYear();
    const m = hoje.getMonth() - nascimento.getMonth();
    if (m < 0 || (m === 0 && hoje.getDate() < nascimento.getDate())) {
      idade--;
    }

    if (idade < 0 || idade > 17) {
      alert('O paciente deve ter entre 0 e 17 anos.');
      event.preventDefault();
    }
  });

  // Validação do tamanho do arquivo (até 5MB)
  document.getElementById('laudo').addEventListener('change', function () {
    const file = this.files[0];
    if (file && file.size > 5 * 1024 * 1024) {
      alert('O laudo deve ter no máximo 5 MB.');
      this.value = '';
    }
  });
</script>

</body>
</html>
