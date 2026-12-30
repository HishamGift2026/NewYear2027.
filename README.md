index.html

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>إلى هشام | من ملاك ♡</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 background:#260812;
 color:#f8e8dc;
 font-family:Tahoma,Arial,sans-serif;
 text-align:center;
}
.page{
 min-height:100vh;
 padding:24px 15px;
 background:
 radial-gradient(ellipse at top,#70243b 0%,#390d20 48%,#19050d 100%);
}
.frame{
 max-width:650px;
 margin:15px auto;
 padding:25px 17px;
 border:2px solid #cda58c;
 outline:1px solid #cda58c;
 outline-offset:5px;
 border-radius:15px;
 background:rgba(31,5,15,.8);
}
.ornament{color:#e6bca7;font-size:27px;margin:18px}
h1{font-family:Georgia,serif;font-size:35px;color:#f4d5c3}
h2{color:#e9bba7;font-size:23px}
p{line-height:2;font-size:17px}
.names{font-size:32px;color:#f5c9b5;line-height:2}
.small{font-size:14px;color:#d7a995}
button{
 border:1px solid #e9c6b2;
 border-radius:30px;
 background:#8e2e49;
 color:white;
 padding:13px 25px;
 font-size:17px;
 margin:12px;
 cursor:pointer;
}
section{display:none}
section.active{display:block}
.photo{
 width:100%;
 max-width:440px;
 min-height:190px;
 object-fit:cover;
 border:7px solid #f1ddca;
 outline:1px solid #bd947b;
 margin:15px auto;
}
.video{
 width:100%;
 max-width:440px;
 margin:15px auto;
 border:5px solid #e6c9b6;
}
.music{padding:20px;border:1px solid #cda58c;border-radius:12px}
</style>
</head>
<body>
<div class="page">

<section id="cover" class="active">
 <div class="frame">
  <div class="ornament">❀ ♡ ❀</div>
  <p>هناك هدايا لا تُقاس بقيمتها، بل بما تحمله من مشاعر.</p>
  <h1>إلى هشام...</h1>
  <p>من ملاك ♡</p>
  <div class="ornament">✧ ✧ ✧</div>
  <p>صفحة صغيرة تحمل أمنيات كبيرة...</p>
  <button onclick="show('start')">افتح هديتك ♡</button>
  <p class="small">بداية عام 2027</p>
 </div>
</section>

<section id="start">
 <div class="frame">
  <div class="ornament">❀ ❀ ❀</div>
  <h1>ملاك ♡ هشام</h1>
  <p>عام جديد، وأمنيات جديدة، وذكريات نريد أن تبقى جميلة.</p>
  <p>هذه الصفحات جمعتها بعناية، لتكون ذكرى لطيفة مع بداية سنة جديدة.</p>
  <button onclick="show('letters')">تابع الحكاية</button>
 </div>
</section>

<section id="letters">
 <div class="frame">
  <div class="ornament">♡ ❀ ♡</div>
  <h2>إلى صاحب الاسم الجميل</h2>
  <p>
  مع بداية عام جديد، أتمنى لك أيامًا مطمئنة،
  وأخبارًا تفرح قلبك، وخطوات يرافقها التوفيق.
  أتمنى أن تحمل لك هذه السنة كل ما تتمناه،
  وأن تبقى ابتسامتك حاضرة في أيامك.
  </p>
  <p>كل عام وأنت بخير يا هشام ♡</p>
  <button onclick="show('photos')">ذكريات بالصور</button>
 </div>
</section>

<section id="photos">
 <div class="frame">
  <h2>صور تحتفظ بالذكرى</h2>
  <p>هنا سنضع صورنا المختارة داخل إطارات كلاسيكية.</p>
  <div class="photo" style="display:grid;place-items:center;color:#7b3046">
   مكان الصورة الأولى
  </div>
  <div class="photo" style="display:grid;place-items:center;color:#7b3046">
   مكان الصورة الثانية
  </div>
  <button onclick="show('videos')">مشاهد وذكريات</button>
 </div>
</section>

<section id="videos">
 <div class="frame">
  <h2>لحظات تستحق أن تبقى</h2>
  <p>سنضيف هنا الفيديوهات الثلاثة بعد ربط ملفاتها.</p>
  <p class="small">الفيديوهات ستظهر هنا بعد إضافة مساراتها الصحيحة.</p>
  <button onclick="show('song')">إلى الأغنية ♡</button>
 </div>
</section>

<section id="song">
 <div class="frame">
  <h2>أغنية لها حكاية</h2>
  <div class="music">
   <p>♡ موسيقى وذكرى ♡</p>
   <p class="small">سنضيف ملف الأغنية هنا.</p>
  </div>
  <button onclick="show('ending')">الرسالة الأخيرة</button>
 </div>
</section>

<section id="ending">
 <div class="frame">
  <div class="ornament">❀ ♡ ❀</div>
  <h1>مرحبًا 2027</h1>
  <p>
  يا رب اجعلها سنة خير وسلام،
  سنة تتحقق فيها الأمنيات،
  وتطمئن فيها القلوب،
  وتُكتب لنا فيها أجمل الأقدار.
  </p>
  <h2>ملاك ♡ هشام</h2>
  <p>كل عام والقادم أجمل بإذن الله.</p>
  <div class="ornament">✧ ❀ ✧</div>
 </div>
</section>

</div>
<script>
function show(id){
 document.querySelectorAll('section').forEach(s=>s.classList.remove('active'));
 document.getElementById(id).classList.add('active');
 window.scrollTo(0,0);
}
</script>
</body>
</html>
