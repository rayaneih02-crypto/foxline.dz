<!DOCTYPE html>

<html lang="ar" dir="rtl">

<head>

&nbsp;   <meta charset="UTF-8">

&nbsp;   <title>Foxline DZ</title>

&nbsp;   <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">

&nbsp;   <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">

&nbsp;   <style>

&nbsp;       body { font-family: sans-serif; background: #fafafa; color: #222; }

&nbsp;       .nav-main { background: #001d3d !important; padding: 15px 0; }

&nbsp;       .fox-hero { 

&nbsp;           background: linear-gradient(rgba(0,29,61,0.85), rgba(0,29,61,0.85)), url('https://images.unsplash.com/photo-1586528116311-ad8dd3c8310d?w=1200');

&nbsp;           background-size: cover; padding: 120px 0; color: #fff;

&nbsp;       }

&nbsp;       .f-btn { background: #ff5400; color: #fff; border: none; padding: 12px 28px; font-weight: bold; text-decoration: none; display: inline-block; border-radius: 2px; }

&nbsp;       .f-btn:hover { background: #ff4800; color: #fff; }

&nbsp;       .box-item { background: #fff; padding: 30px; border: 1px solid #eee; margin-bottom: 25px; }

&nbsp;       .box-item i { font-size: 35px; color: #ff5400; margin-bottom: 20px; }

&nbsp;       .stats-bar { background: #000814; color: #fff; padding: 50px 0; }

&nbsp;       .val { font-size: 40px; font-weight: 800; color: #ff5400; display: block; }

&nbsp;   </style>

</head>

<body>



<nav class="navbar navbar-dark nav-main">

&nbsp;   <div class="container">

&nbsp;       <a class="navbar-brand" href="#">FOXLINE DZ</a>

&nbsp;       <a href="#contact" class="f-btn">إبدأ الآن</a>

&nbsp;   </div>

</nav>



<header class="fox-hero text-center">

&nbsp;   <div class="container">

&nbsp;       <h1 class="display-4 fw-bold">المنصة اللوجستية الأولى في الجزائر</h1>

&nbsp;       <p class="fs-5 mt-3">نربطك بأفضل شركات النقل والمخازن والموردين بضغطة زر واحدة</p>

&nbsp;   </div>

</header>



<section class="container my-5 py-4">

&nbsp;   <div class="row text-center">

&nbsp;       <div class="col-md-3">

&nbsp;           <div class="box-item">

&nbsp;               <i class="fas fa-truck-loading"></i>

&nbsp;               <h5>النقل</h5>

&nbsp;               <p class="small">حلول شحن لكل الولايات</p>

&nbsp;           </div>

&nbsp;       </div>

&nbsp;       <div class="col-md-3">

&nbsp;           <div class="box-item">

&nbsp;               <i class="fas fa-warehouse"></i>

&nbsp;               <h5>التخزين</h5>

&nbsp;               <p class="small">مساحات آمنة وذكية</p>

&nbsp;           </div>

&nbsp;       </div>

&nbsp;       <div class="col-md-3">

&nbsp;           <div class="box-item">

&nbsp;               <i class="fas fa-box"></i>

&nbsp;               <h5>التغليف</h5>

&nbsp;               <p class="small">تجهيز احترافي للسلع</p>

&nbsp;           </div>

&nbsp;       </div>

&nbsp;       <div class="col-md-3">

&nbsp;           <div class="box-item">

&nbsp;               <i class="fas fa-handshake"></i>

&nbsp;               <h5>الموردين</h5>

&nbsp;               <p class="small">شبكة توريد موثوقة</p>

&nbsp;           </div>

&nbsp;       </div>

&nbsp;   </div>

</section>



<div class="stats-bar text-center">

&nbsp;   <div class="container">

&nbsp;       <div class="row">

&nbsp;           <div class="col-md-4">

&nbsp;               <span class="val">+500</span>

&nbsp;               <span>ناقل معتمد</span>

&nbsp;           </div>

&nbsp;           <div class="col-md-4">

&nbsp;               <span class="val">25%</span>

&nbsp;               <span>توفير التكاليف</span>

&nbsp;           </div>

&nbsp;           <div class="col-md-4">

&nbsp;               <span class="val">58</span>

&nbsp;               <span>ولاية</span>

&nbsp;           </div>

&nbsp;       </div>

&nbsp;   </div>

</div>



<footer class="py-4 text-center border-top">

&nbsp;   <div class="container">

&nbsp;       <p class="mb-0 text-muted">© 2026 Foxline DZ. All Rights Reserved.</p>

&nbsp;   </div>

</footer>



<script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>

<script>

&nbsp;   $('.f-btn').click(function(e){

&nbsp;       if(this.hash !== ""){

&nbsp;           e.preventDefault();

&nbsp;           var h = this.hash;

&nbsp;           $('html, body').animate({scrollTop: $(h).offset().top}, 700);

&nbsp;       }

&nbsp;   });

</script>

</body>

</html>

