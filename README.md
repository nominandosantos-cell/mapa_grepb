<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Mapa Interativo GRE - Paraíba</title>

<style>
body{
font-family: Arial;
text-align:center;
}

#info{
margin-top:20px;
padding:15px;
border:1px solid #ccc;
width:60%;
margin-left:auto;
margin-right:auto;
background:#f5f5f5;
}
</style>

<script>
function mostrarGRE(nome, sede, link){

document.getElementById("info").innerHTML =
"<h3>"+nome+"</h3>" +
"<p><b>Sede:</b> "+sede+"</p>" +
"<a href='"+link+"' target='_blank'>Ver informações completas</a>";

}
</script>

</head>

<body>

<h2>Gerências Regionais de Educação - Paraíba</h2>

<img src="https://static.paraiba.pb.gov.br/2015/04/MAPA-PB-GREs.eps_.pdf"
usemap="#mapaPB"
width="800">

<map name="mapaPB">

<area shape="circle" coords="520,420,20"
onclick="mostrarGRE('1ª GRE','João Pessoa','https://paraiba.pb.gov.br/diretas/ode/regioes-1')">

<area shape="circle" coords="470,350,20"
onclick="mostrarGRE('2ª GRE','Guarabira','https://paraiba.pb.gov.br')">

<area shape="circle" coords="380,360,20"
onclick="mostrarGRE('3ª GRE','Campina Grande','https://paraiba.pb.gov.br')">

<area shape="circle" coords="350,250,20"
onclick="mostrarGRE('4ª GRE','Cuité','https://paraiba.pb.gov.br')">

<area shape="circle" coords="300,480,20"
onclick="mostrarGRE('5ª GRE','Monteiro','https://paraiba.pb.gov.br')">

<area shape="circle" coords="300,300,20"
onclick="mostrarGRE('6ª GRE','Patos','https://paraiba.pb.gov.br')">

<area shape="circle" coords="180,320,20"
onclick="mostrarGRE('7ª GRE','Itaporanga','https://paraiba.pb.gov.br')">

<area shape="circle" coords="220,200,20"
onclick="mostrarGRE('8ª GRE','Catolé do Rocha','https://paraiba.pb.gov.br')">

<area shape="circle" coords="120,220,20"
onclick="mostrarGRE('9ª GRE','Cajazeiras','https://paraiba.pb.gov.br')">

<area shape="circle" coords="150,260,20"
onclick="mostrarGRE('10ª GRE','Sousa','https://paraiba.pb.gov.br')">

<area shape="circle" coords="220,360,20"
onclick="mostrarGRE('11ª GRE','Princesa Isabel','https://paraiba.pb.gov.br')">

<area shape="circle" coords="460,450,20"
onclick="mostrarGRE('12ª GRE','Itabaiana','https://paraiba.pb.gov.br')">

<area shape="circle" coords="240,260,20"
onclick="mostrarGRE('13ª GRE','Pombal','https://paraiba.pb.gov.br')">

<area shape="circle" coords="520,320,20"
onclick="mostrarGRE('14ª GRE','Mamanguape','https://paraiba.pb.gov.br')">

</map>

<div id="info">
Clique em uma região do mapa para ver informações
</div>

</body>
</html>
