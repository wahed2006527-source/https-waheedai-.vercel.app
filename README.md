<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>WaheedAI</title>
<style>
  body { background-color: #121212; color: #f5f5f5; font-family: 'Cairo', sans-serif; text-align: center; padding: 50px;}
  input { padding: 10px; width: 300px; border-radius: 5px; border: none; margin-top: 20px;}
  button { padding: 10px 20px; margin-left: 10px; background-color: #6b00ff; color: white; border: none; border-radius: 5px; cursor: pointer;}
  button:hover { background-color: #9c4dff;}
  .output { margin-top: 30px; font-size: 20px; }
  h1 { color: #ffcc00; }
</style>
</head>
<body>
<h1>WaheedAI</h1>
<p>اكتب كلمة لتوليد قصيدة شعرية:</p>
<input type="text" id="keyword" placeholder="مثال: الحب">
<button onclick="generatePoem()">توليد الشعر</button>
<div class="output" id="output"></div>

<script>
function generatePoem() {
  const keyword = document.getElementById('keyword').value;
  if (!keyword) return alert('اكتب كلمة أولاً!');
  
  // هنا مجرد توليد تجريبي
  const poem = `يا ${keyword} يا نجم في السماء
يلمع في قلبي ويزيد الأمل والضياء
يا ${keyword} سر الحياة والجمال
يبقى معنا رغم كل الأحوال`;
  
  document.getElementById('output').innerText = poem;
}
</script>
</body>
</html>
