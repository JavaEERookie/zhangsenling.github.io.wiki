父页面
```java
  //查找已有用户功能          
     $("#username").blur(function(){
       var uname = encodeURI($("#username").val(), "UTF-8");
       if($("#username").val()=="")return;
       $.ajax({
               type: "POST",                                                  //提交方式
               contentType: "application/json; charset=utf-8",                //内容类型
               dataType: "json",                                              //类型
               url: "${ctx}/pages/ZzglMangers/judgMentUser.do?username="+uname,                //提交的页面，方法名                                          //参数，如果没有，可以为null
               success: function (data) {
               if(data.status=='1'){                                     //如果执行成功，那么执行此方法
                  if(confirm("用户已经存在，是否查看此用户的具体信息？")){
                     if(navigator.userAgent.indexOf("Chrome") >0 ){       //判断是否为Chrome浏览器解决showModalDialog兼容性问题
                         var winOption = "height=294px,width=555px,top=50,left=50,toolbar=no,location=no,directories=no,status=no,menubar=no,scrollbars=yes,resizable=yes,fullscreen=0";
    	                 ret = window.open("${ctx}/pages/pc/sys/zzjg/userListForm.jsp",window, winOption);    	                   
    	                 return  ret;
                      }else{
                         ret = window.showModalDialog("${ctx}/pages/pc/sys/zzjg/userListForm.jsp",window,"dialogWidth=555px;dialogHeight=294px"); 
                         return ret; 
                        }                                                                      
                    }                                     
                    }                                                         
                 },
                 error: function (err) {                                        //如果执行不成功，那么执行此方法                    
                 }                 
             });
      });     
    });
    function winreturn(depId){
      window.location.href = "${ctx}/pages/ZzglMangers/loadUser.do?depId="+depId;
    }
```
子页面   userListForm.jsp
```java
<script type="text/javascript">
   ///alert("aiflhain");
   $("#submintBtn").live("click",function(){        
        var depId = $("input:[type='checkbox']:checked").val();
        if(navigator.userAgent.indexOf("Chrome") >0 ){
             window.opener.winreturn(depId);                            //调用父页面方法
        }else{
             window.parent.dialogArguments.winreturn(depId);            //调用父页面方法
        }
        window.close();
      });
 </script>
  </head>  
  <body>

  <!-- 根据名字获取用户列表 --> 
    <table style="width:100%;border:1px white solid">  
    <tr bgcolor="#4F81BD"style="color: #fff;">
        <th width="5%">&nbsp;</th>  
        <th width="30%">姓名</th>  
        <th width="40%">所属组织</th>  
    </tr>  
    <c:forEach items="${ulist}" var="dep" varStatus="st">  
        <tr bgcolor="${status.index%2 == 0?'#D0D8E8':'#E9EDF4'}">  
           <td><input type="checkbox" name="checkbox" id="checkbox" value="${dep.depId}"/></td>
           <td>${dep.userName}</td>
           <td>${dep.orgName}</td> 
        </tr>  
    </c:forEach>  
  </table>
   
   <div class="form-bottom" >
     <div class="btn-two">
      <a class="#"  id="submintBtn"><img src="${ctx}/pages/pc/static/sys/images/keep-icon.png" />确定</a>
     </div>
   </div>
  </body>
</html>
```