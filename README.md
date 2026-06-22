<!DOCTYPE html>
<html>

<head>

<title>
IT Asset Management
</title>


<style>

body{
font-family:Arial;
background:#eef2f7;
padding:30px;
}


h1{
color:#1d4ed8;
}


input{

padding:12px;
width:300px;

}


.card{

background:white;
padding:20px;
margin-top:20px;
border-radius:12px;
box-shadow:0 2px 8px #ccc;

}


.title{

background:#1e293b;
color:white;
padding:10px;

}



.grid{

display:grid;
grid-template-columns:repeat(2,1fr);
gap:10px;

}



.status{

font-weight:bold;
color:green;

}



</style>


</head>


<body>


<h1>
💻 IT ASSET MANAGEMENT
</h1>


<input 
placeholder="Cari User / Hostname / IP..."
onkeyup="searchPC(this.value)"
>



<div id="data"></div>



<script>


let pc=[


{


id:"PC-001",

user:"Ahmad",

dept:"Finance",

hostname:"FIN-PC01",

ip:"192.168.1.10",

merk:"Lenovo ThinkCentre",

tahun:"2023",

status:"Aktif",



cpu:"Intel Core i5-10400",

motherboard:"ASUS B460M",

ram:"16GB DDR4",

psu:"450W",

monitor:"LG 24 Inch",



os:"Windows 11 Pro",

antivirus:"Windows Defender",

aplikasi:"Microsoft Office, Accounting",



tanggal:"20-06-2026",

kerusakan:"SSD Error",

tindakan:"Ganti SSD 512GB"



},



{


id:"PC-002",

user:"Budi",

dept:"Gudang",

hostname:"GUD-PC02",

ip:"192.168.1.20",

merk:"Rakitan",

tahun:"2022",

status:"Aktif",



cpu:"Intel Core i3",

motherboard:"Gigabyte H510",

ram:"8GB",

psu:"400W",

monitor:"AOC 22 Inch",



os:"Windows 10",

antivirus:"Avast",

aplikasi:"Warehouse System",



tanggal:"01-05-2026",

kerusakan:"Lambat",

tindakan:"Tambah RAM"



}


];




function tampil(data){


let html="";



data.forEach(x=>{


html+=`

<div class="card">


<h2>${x.id} - ${x.merk}</h2>


<div class="grid">


<div>

<h3 class="title">
DATABASE
</h3>

User :
${x.user}<br>

Departemen :
${x.dept}<br>

Hostname :
${x.hostname}<br>

IP :
${x.ip}<br>

Tahun :
${x.tahun}<br>

Status :
<span class="status">
${x.status}
</span>


</div>



<div>


<h3 class="title">
SPESIFIKASI
</h3>


CPU :
${x.cpu}<br>

Motherboard :
${x.motherboard}<br>

RAM :
${x.ram}<br>

PSU :
${x.psu}<br>

Monitor :
${x.monitor}


</div>



<div>


<h3 class="title">
SOFTWARE
</h3>


OS :
${x.os}<br>

Antivirus :
${x.antivirus}<br>

Aplikasi :
${x.aplikasi}


</div>




<div>


<h3 class="title">
RIWAYAT
</h3>


Tanggal :
${x.tanggal}<br>

Kerusakan :
${x.kerusakan}<br>

Tindakan :
${x.tindakan}


</div>


</div>


</div>


`;


});


document.getElementById("data").innerHTML=html;


}




function searchPC(kata){


kata=kata.toLowerCase();


let hasil=pc.filter(x=>


x.user.toLowerCase().includes(kata)

||

x.hostname.toLowerCase().includes(kata)

||

x.ip.includes(kata)



);


tampil(hasil);


}




tampil(pc);



</script>



</body>

</html>
