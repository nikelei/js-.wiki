<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <!-- <link rel="stylesheet" href="styles/style.css"> -->
    <style>
        *{
    margin: 0;
    padding: 0;
}

#login{
    position: fixed !important;
    width: 315px;
    height: auto;
    padding: 10px;
    font-family: '黑体';
    font-size: 20px;
    z-index: 100;
    background-color:#cacace;
    border-radius:10px;
    left:50%; 
    top:30%;
    transform:translate(-50%,-50%); 
    -webkit-transform:translate(-50%,-50%);
}
#close{
    position: absolute;
    left: 310px;
    top: -15px;
    opacity: 0.9;
    cursor: pointer;
}
#mask{ 
    background-color:#ccc;
    opacity:0.5;
    filter: alpha(opacity=50); 
    position:absolute; 
    left:0;
    top:0;
    z-index:50;
    }
#newName{
    display: block;
    margin: 20px auto auto ;
    width: 80%;
    height: 50px;
    line-height: 50px;
    text-align: center;
    border: 1px solid #666;
    border-radius:8px;
}
#sureName{
    display: block;
    margin: 10px auto;
    width: 70px;
    height: 30px;
    font-family: '黑体';
    font-size: 20px;
    border-radius:5px;
    background-color: #838394;
    border: none;
    cursor: pointer;
}
#sureName:hover{
    background-color: #bcbccc;
    color: gray;
}
#communit{
    position: relative;
    margin: 10px auto;
    width: 40%;
    padding: 5px;
    background-color: white;
    z-index: 10;
    border: 1px solid #ccc;

}
#name{
    width: 100%;
    height: 50px;
    line-height: 50px;
    margin-left: 30px;
    /*box-shadow: 20px 20px 20px #ccc;*/
}
#area{
    position: relative;
    background-color: white;
    height:400px;
    line-height: 15px;
    overflow:auto;
    border-top: 1px solid #ccc;
    /*border-bottom: none;*/
}
::-webkit-scrollbar{
    width:4px;
}
::-webkit-scrollbar-track{
    background-color:#bee1eb;
}
::-webkit-scrollbar-thumb{
    border-radius: 10px;  
    -webkit-box-shadow: inset 0 0 6px rgba(0,0,0,.3);  
    background-color: #555; 
}
::-webkit-scrollbar-thumb:hover {
    background-color:#9c3
}
::-webkit-scrollbar-thumb:active {
    background-color:#00aff0
}   
#inbox{
    position: relative;
    width: 100%;
    background-color: white;
    margin: 0 auto;
    /*border: 1px solid #ccc;*/
    /*border-top: none;*/

    overflow: hidden;
}
#inp{
    width: 76%;
    resize: none;
    height: 50px;
    line-height: 20px;
    font-size: 15px;
    border: none;
    float: left;
    /*border: none;*/
    border: 1px solid #ccc;
    -webkit-border-radius:7px;
    -moz-border-radius:7px;
    border-radius: 7px;
}
#sub{
    /*position: relative;*/
    /*display: inline-block;*/
    width: 23%;
    height: 30px;
    right: 0;
    bottom: 20px;
    float: right;
    margin: 10px auto;
    overflow: hidden;
}
#face{
    width: 45%;
    height: 30px;
    /*background-color: black;*/
    float: left;
    text-align: center;
    /*background: url(imgs/faceimgs/icon.png) -30px -18px;*/
}
#face img{
    position: relative;
    margin: -169px 0 0 3px;
    width:30px;
    cursor: pointer;
}
#face img:hover{
    position: relative;
    margin: -743px 0 0 3px;
    width:30px;
}
#faces{
    position: absolute;
    display: none;
    height: 90px;
    width: 97%;
    z-index: 100;
    bottom: 50px;
    /*background-color: white;*/
    margin: 10px auto;
    border : 1px solid #eec;

    overflow: auto;
    background-color: #ffe;
}
#sure{
    display: inline-block;
    width: 50%;
    height: 30px;
    margin: auto ;
    margin-right: 3%;
    /*left: 3%;*/
    bottom: 20px;
    border: none;
    border-radius: 7px;
    cursor: pointer;
    float: right;
}

.news{
    position: relative;
    top:5px;
    clear: both;
}
.pic{
    position: relative;
    width: 40px;
    height: 40px;
    background: url('./imgs/20691741.jpg') no-repeat ;
    border: 1px solid #ccc;
    margin: 6px 5px;
    float: right;
}
.newsborder{
    position: relative;
    border: 1px solid #ccc;
    border-radius: 10px;
    word-spacing: 2px;
    width:70%;
    line-height: 20px;
    min-height: 20px;
    margin: 13px 5px;
    padding: 5px;
    background-color: lavender;
    float: right;
    text-align: left;
    opacity: 0.7;
    /*left: 85%;*/
}
.newsborder:hover{

    opacity: 1;

}
/*.nm{

    position: absolute;
    
    height: 20px;
    font-size: 10px;
    margin-left: -100%;
    text-align: right; 
}*/

    </style>
    <script src="http://libs.baidu.com/jquery/1.9.1/jquery.js"></script>
    <!-- <script type="text/javascript" src="js/jquery-3.1.0.min.js"></script> -->
    <!-- <script type="text/javascript" src="js/jquery.validate-1.13.1.js"></script> -->
    
    <!-- <script type="text/javascript" src="js/jquery.qqFace.js"></script> -->
    <script type="text/javascript" src="js/chat.js"></script>

    <script type="text/javascript" >
        $(document).ready(function(){
    
//设置遮罩层
    var Xwidth=document.documentElement.clientWidth;
    var Yheight=document.documentElement.clientHeight;
    mask.style.width=Xwidth+"px";
    mask.style.height=Yheight+"px";
    mask.style.background="black";
//设置登陆框位置
    var Lwidth=login.offsetWidth;
    var LHeight=login.offsetHeight;
    // $('#login').css('left',(Xwidth-Lwidth)/2+"px");
    // $('#login').css('top',(Yheight-LHeight)/4+"px");
        $("#login").css("display","none");
        $("#mask").css("display","none");

        $('.dl').on('click',function(){
            show()
        });
        $("#sure").attr("disabled","disabled");
        // $("#face").attr("disabled","disabled");
        // $("#sure").attr("cursor","auto");

//确定聊天昵称
    $("#sureName").click(sname);
    function sname(){
        if ($("#newName").val()) {

            $("#name").text($("#newName").val());
            $("#name").css("color","#4f1f31");
            close();
            $("#sure").attr("disabled",false);
        }
    }
    $("#close").click(close);
    document.onkeydown = function (event) {
        var e = event || window.event || arguments.callee.caller.arguments[0];
        //关闭登陆页面
        if(e && e.keyCode==27){ // 按 Esc要做的事情
            close();
        }
        if(e && e.keyCode==13){ // enter 键要做的事情
            sname();
            send();
        }
    };
    //表情
    var flag=true;
    $("#face").click(function () {
        if (flag) {
            if ($("#faces").css("display","none")) {
                $("#faces").css("display","block");
            }
            flag=false; 
        }else {
            $("#faces").css("display","none");
            flag=true;
        }
        
    })
    // $("#face").show($(this).attr('src'));
    var img_urls = [];
        for (var i = 0; i < 60; ++i) {
            
             img_urls.push("imgs/faceimgs/emo_"+(i+1)+".gif");

             $("#faces").prepend('<img src="'+img_urls[i]+'"/>');
             $("#faces img").addClass('faces');
             $(".faces").attr("id",i);
             $('.faces').css("margin","3px 0 1px 3px");
        
        }
    
        // $("#faces img").attr('id',i);
       // }
//插入表情

    $("#faces>img").on("click",function () {
        // insertFace(this);
        var src=$(this).attr("src");
        var inp=$("#inp").val();
            inp= inp + '[emoji:' + $(".faces").id + ']';

        $("#faces").css("display","none");
        flag=true;
        // $("#inp").val($('<img src="+src+"/>'));
    })

    
    
//  function insertFace(e) {
//  //  for (var i = 0; i < 61; i++) {
//           alert($(e).attr("src"));

//  // }
// }
//发送聊天内容
    $("#sure").on('click',function () {
        send(); 
    })
    function send() {
        if ($("#inp").val()) {
            // flag++;
            var pic=$('<div class="pic"></div>')    ;
            var message=$('<div class="newsborder"></div>').text($("#inp").val());
            var newMessage=$('<div class="news"></div>').append(pic,message);
                // newMessage=$(newMessage).append(message);
            $("#area").append(newMessage);
            $("#inp").val("").focus();
        }
    }

//登陆页面的显示与关闭
    function show(){
        $("#login").css("display","block");
        $("#mask").css("display","block");
        $("#newName").focus();
    }
    function close(){
        $("#login").css("display","none");
        $("#mask").css("display","none");
    }
//设置拖动
    // var pageX=





























































})

    </script>
    <!-- <script type="text/javascript" src="js/layer.js"></script> -->
</head>
<body>
<div id="login">
	<img src="./imgs/1145070.gif" alt="close" id="close">
	请输入本次昵称：(不超过5个字)
	<input type="text" id="newName" name="newName">
	<input type="submit" id="sureName" value="确 定">
</div>
<div id="mask"></div>
<div id="communit">
	<div id="name" >欢迎你：<a href="javascript:;" class="dl">登陆</a></div>
    <div id="area" >
    </div>
    <div id="faces"></div>
    <div id="inbox">
        <textarea name="inp" id="inp" ></textarea>

        <div id="sub">
            <div id="face" class="emotion"><img src="imgs/faceimgs/icon.png" alt=""></div>
            <input type="submit" id="sure" value="发送">
        </div>
        
    </div>
</div>
</body>
</html>
