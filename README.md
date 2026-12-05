<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Gửi hình ảnh</title>
<style>
:root{
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px);
  padding-bottom:env(safe-area-inset-bottom,0px);
  --bg:#eef3f1; --surface:#ffffff; --ink:#16302b; --muted:#5c726c;
  --line:#c9d6d1; --accent:#1f6f5c; --accent-ink:#ffffff; --err:#b3261e; --ok:#1f6f5c;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#0f1c19; --surface:#172824; --ink:#e6f0ec; --muted:#9bb2ab;
    --line:#2c4640; --accent:#5fc3a9; --accent-ink:#0b1a16; --err:#f2a8a2; --ok:#5fc3a9;
  }
}
:root[data-theme="dark"]{
  --bg:#0f1c19; --surface:#172824; --ink:#e6f0ec; --muted:#9bb2ab;
  --line:#2c4640; --accent:#5fc3a9; --accent-ink:#0b1a16; --err:#f2a8a2; --ok:#5fc3a9;
}
*{box-sizing:border-box}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0; background:var(--bg); color:var(--ink); font-family:"Be Vietnam Pro","Segoe UI",Roboto,Arial,sans-serif; line-height:1.5; min-height:100vh; display:flex; justify-content:center; padding:32px 16px}
main{width:100%; max-width:440px}
h1{font-size:1.6rem; margin:0 0 4px; letter-spacing:-.01em}
p.sub{margin:0 0 24px; color:var(--muted)}
.card{background:var(--surface); border:1px solid var(--line); border-radius:14px; padding:22px}
label{display:block; font-weight:600; margin-bottom:6px}
input[type=text]{width:100%; padding:12px 14px; font:inherit; color:var(--ink); background:transparent; border:1px solid var(--line); border-radius:10px}
input[type=text]:focus-visible,.drop:focus-within,button:focus-visible{outline:3px solid var(--accent); outline-offset:2px}
.field{margin-bottom:18px}
.drop{position:relative; display:flex; flex-direction:column; align-items:center; justify-content:center; gap:4px; min-height:110px; border:2px dashed var(--line); border-radius:12px; text-align:center; cursor:pointer; overflow:hidden; padding:12px; color:var(--muted)}
.drop.over{border-color:var(--accent); background:color-mix(in srgb,var(--accent) 8%,transparent)}
.drop input{position:absolute; inset:0; opacity:0; cursor:pointer; width:100%; height:100%}
.hint strong{color:var(--ink)}
.thumbs{display:grid; grid-template-columns:repeat(auto-fill,minmax(96px,1fr)); gap:10px; margin-top:12px}
.thumb{position:relative; aspect-ratio:1; border-radius:8px; overflow:hidden; border:1px solid var(--line)}
.thumb img{width:100%; height:100%; object-fit:cover; display:block}
.thumb button{position:absolute; top:4px; right:4px; width:26px; height:26px; padding:0; border-radius:50%; background:rgba(0,0,0,.65); color:#fff; font-size:16px; line-height:1}
.count{margin:8px 0 0; color:var(--muted); font-size:.9rem}
.err{color:var(--err); min-height:1.3em; margin:0 0 10px; font-size:.92rem}
.status{color:var(--muted); min-height:1.3em; margin:0 0 10px; font-size:.92rem}
button{width:100%; padding:13px; font:inherit; font-weight:600; border:0; border-radius:10px; background:var(--accent); color:var(--accent-ink); cursor:pointer}
button:disabled{opacity:.55; cursor:default}
button.ghost{background:transparent; color:var(--ink); border:1px solid var(--line); margin-top:10px}
.result{display:none; text-align:center}
.result h2{margin:0; font-size:1.25rem}
.result p{margin:4px 0 0; color:var(--muted); font-size:.95rem}
.result .thumbs{margin:14px 0}
.result a{color:var(--accent); font-weight:600}
</style>
</head>
<body>
<main>
  <h1>Gửi hình ảnh</h1>

  <section class="card" id="formCard">
    <div class="field">
      <label for="name">Họ tên</label>
      <input type="text" id="name" maxlength="80" autocomplete="name" placeholder="Ví dụ: Hứa Nguyễn Minh Thy">
    </div>
    <div class="field">
      <label for="file">Hình ảnh</label>
      <div class="drop" id="drop">
        <input type="file" id="file" accept="image/*" multiple>
        <div class="hint"><strong>Chạm để chọn ảnh</strong><br>hoặc kéo thả ảnh vào đây</div>
      </div>
      <p class="count" id="count"></p>
      <div class="thumbs" id="thumbs"></div>
    </div>
    <p class="err" id="err" role="alert"></p>
    <p class="status" id="status" aria-live="polite"></p>
    <button type="button" id="send">Gửi</button>
  </section>

  <section class="card result" id="result" aria-live="polite">
    <h2 id="rTitle"></h2>
    <div class="thumbs" id="rThumbs"></div>
    <p id="rInfo"></p>
    <p><a id="rSheet" href="https://docs.google.com/spreadsheets/d/1H8_yq9jzPuD5nr7LpFYzvQq58rl7wB_gwjNYwufD3ig/edit" target="_blank" rel="noopener">Mở bảng tính</a></p>
    <button type="button" class="ghost" id="again">Gửi thêm</button>
  </section>
</main>

<script>
(function(){
  var SHEET_ID="1H8_yq9jzPuD5nr7LpFYzvQq58rl7wB_gwjNYwufD3ig", TAB="Trang tính1";
  var $=function(id){return document.getElementById(id)};
  var nameEl=$("name"), fileEl=$("file"), drop=$("drop"), thumbs=$("thumbs"), countEl=$("count"),
      err=$("err"), statusEl=$("status"), sendBtn=$("send"), formCard=$("formCard"), result=$("result");
  var MAX=15*1024*1024, files=[], urls=[], mcp=null;

  try{
    if(window.claude&&claude.use){claude.use("mcp").then(function(m){mcp=m}).catch(function(){mcp=null})}
  }catch(e){mcp=null}

  function render(){
    thumbs.textContent="";
    urls.forEach(function(u){URL.revokeObjectURL(u)}); urls=[];
    files.forEach(function(f,i){
      var u=URL.createObjectURL(f); urls.push(u);
      var d=document.createElement("div"); d.className="thumb";
      var im=document.createElement("img"); im.src=u; im.alt=f.name;
      var b=document.createElement("button"); b.type="button"; b.textContent="×";
      b.setAttribute("aria-label","Xóa ảnh "+f.name);
      b.addEventListener("click",function(){files.splice(i,1); render()});
      d.appendChild(im); d.appendChild(b); thumbs.appendChild(d);
    });
    countEl.textContent=files.length?("Đã chọn "+files.length+" ảnh"):"";
  }
  function addFiles(list){
    err.textContent="";
    var bad=0;
    Array.prototype.forEach.call(list,function(f){
      if(!/^image\//.test(f.type)||f.size>MAX){bad++;return}
      files.push(f);
    });
    if(bad){err.textContent="Đã bỏ qua "+bad+" tệp không phải ảnh hoặc lớn hơn 15 MB."}
    render();
  }
  fileEl.addEventListener("change",function(){addFiles(fileEl.files); fileEl.value=""});
  ["dragenter","dragover"].forEach(function(t){drop.addEventListener(t,function(e){e.preventDefault();drop.classList.add("over")})});
  ["dragleave","drop"].forEach(function(t){drop.addEventListener(t,function(e){e.preventDefault();drop.classList.remove("over")})});
  drop.addEventListener("drop",function(e){addFiles(e.dataTransfer.files)});

  // Thu nhỏ ảnh về tối đa 1600px, JPEG, rồi trả về base64
  function toBase64(file){
    return createImageBitmap(file).then(function(bmp){
      var s=Math.min(1,1600/Math.max(bmp.width,bmp.height));
      var c=document.createElement("canvas");
      c.width=Math.round(bmp.width*s); c.height=Math.round(bmp.height*s);
      var ctx=c.getContext("2d"); ctx.fillStyle="#fff"; ctx.fillRect(0,0,c.width,c.height);
      ctx.drawImage(bmp,0,0,c.width,c.height);
      return new Promise(function(res,rej){
        c.toBlob(function(b){
          if(!b){rej(new Error("resize"));return}
          var r=new FileReader();
          r.onload=function(){res(String(r.result).split(",")[1])};
          r.onerror=function(){rej(new Error("read"))};
          r.readAsDataURL(b);
        },"image/jpeg",0.85);
      });
    });
  }

  function explain(e){
    var c=e&&e.code;
    if(c==="approval_required"||c==="not_in_manifest")return "Bạn cần cho phép trang này dùng Google Drive và Google Sheets khi claude.ai hỏi, rồi bấm Gửi lại.";
    if(c==="server_not_connected")return "Chưa kết nối Google Drive hoặc Google Sheets. Hãy thêm trong Cài đặt → Trình kết nối của claude.ai.";
    if(c==="needs_reauth")return "Kết nối Google đã hết hạn. Hãy kết nối lại trong Cài đặt → Trình kết nối.";
    if(c==="blocked_by_policy")return "Tổ chức của bạn không cho phép thao tác này.";
    if(c==="tool_error")return "Google báo lỗi khi lưu dữ liệu. Hãy kiểm tra quyền chỉnh sửa bảng tính rồi thử lại.";
    if(c==="server_unavailable"||c==="upstream_error")return "Không kết nối được Google lúc này. Dữ liệu có thể đã được lưu một phần, hãy kiểm tra bảng tính trước khi gửi lại.";
    return "Không gửi được. Hãy thử lại.";
  }

  sendBtn.addEventListener("click",function(){
    var n=nameEl.value.trim();
    err.textContent="";
    if(!n){err.textContent="Hãy nhập họ tên.";nameEl.focus();return}
    if(!files.length){err.textContent="Hãy chọn ít nhất một hình ảnh.";return}
    if(!mcp){err.textContent="Trang này cần được mở trong claude.ai để gửi vào Google Sheets.";return}
    sendBtn.disabled=true;
    var when=new Date().toLocaleString("vi-VN"), stamp=Date.now(), rows=[], i=0;

    function next(){
      if(i>=files.length){return Promise.resolve()}
      var f=files[i], idx=i+1;
      statusEl.textContent="Đang tải ảnh "+idx+"/"+files.length+"…";
      return toBase64(f).then(function(b64){
        return mcp.callTool("Google Drive","create_file",{
          title:n+" - "+stamp+" - "+idx+".jpg",
          base64Content:b64,
          contentMimeType:"image/jpeg",
          disableConversionToGoogleType:true
        });
      }).then(function(res){
        var p=res&&res.payload, link=p&&(p.viewUrl||(p.file&&p.file.viewUrl));
        if(!link){throw {code:"upstream_error"}}
        rows.push([when,n,f.name,link]);
        i++; return next();
      });
    }

    next().then(function(){
      statusEl.textContent="Đang ghi vào bảng tính…";
      return mcp.callTool("Google Sheets","append_values",{spreadsheetId:SHEET_ID,range:TAB+"!A1",values:rows});
    }).then(function(){
      $("rTitle").textContent="Đã gửi, "+n;
      var rt=$("rThumbs"); rt.textContent="";
      files.forEach(function(f){
        var d=document.createElement("div"); d.className="thumb";
        var im=document.createElement("img"); im.src=URL.createObjectURL(f); im.alt=f.name;
        d.appendChild(im); rt.appendChild(d);
      });
      $("rInfo").textContent=files.length+" ảnh đã lưu vào Google Drive và ghi vào bảng tính.";
      formCard.style.display="none"; result.style.display="block";
      statusEl.textContent=""; sendBtn.disabled=false;
    }).catch(function(e){
      statusEl.textContent="";
      var done=rows.length;
      err.textContent=explain(e)+(done&&done<files.length?" (Đã tải "+done+"/"+files.length+" ảnh lên Drive, chưa ghi vào bảng tính.)":"");
      sendBtn.disabled=false;
    });
  });

  $("again").addEventListener("click",function(){
    files=[]; fileEl.value=""; nameEl.value=""; render();
    result.style.display="none"; formCard.style.display="block"; nameEl.focus();
  });
})();
</script>
</body>
</html>
