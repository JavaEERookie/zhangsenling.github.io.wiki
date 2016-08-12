Welcome to the zhangsenling.github.io wiki!

需要导入ajaxfileupload.js
```java  
<script src="${ctx}/pages/pc/static/jquery/ajaxfileupload.js" type="text/javascript"></script>

HTML
   <div id="preview"></div>   
   <input type="file" id="file" name="imgFile" onchange="preview(this)"/><br/>
   <input type="hidden" id="flag" name="flag" value="ajax文件上传"/>
   <input type="button" id="btnUpload" value="上传图片" />



Js代码
    //图片上传前预览
     function preview(file)  {  
        var prevDiv = document.getElementById('preview');  
        if (file.files && file.files[0])  {  
            var reader = new FileReader();  
            reader.onload = function(evt){  
               prevDiv.innerHTML = '<img src="' + evt.target.result + '" width="400" height="210"/>'; 
            }    
          reader.readAsDataURL(file.files[0]);  
         } else {  
           prevDiv.innerHTML = '<div class="img" style="filter:progid:DXImageTransform.Microsoft.AlphaImageLoader(sizingMethod=scale,src=\'' + file.value + '\'"></div>';  
         }  
     }  
                
  $(function(){
       //上传图片
       $("#btnUpload").click(function() {
               var orgname = $("#orgname").val(); 
               //window.location.href = "${ctx}/pages/Upload/getParameter.do?orgname="+orgname;
               ajaxFileUpload(orgname);
       });
    });
    function ajaxFileUpload(orgname) {        
        var elementIds=["flag"]; //flag为id、name属性名
        $.ajaxFileUpload({
            url: "${ctx}/pages/Upload/fileUpload.do", 
            data: {orgname:orgname},
            type: 'post',
            secureuri: false, //一般设置为false
            fileElementId: 'file', // 上传文件的id、name属性名
            dataType: 'text', //返回值类型，一般设置为json、application/json
            elementIds: elementIds, //传递参数到服务器
            success: function(data){
                ///var obj = eval("("+data+")");   
                alert("上传成功");
                $("#preview").hide();
            },
            error: function(data, status, e){ 
                alert(e);
            }
        });
        //return false;
    }


Java代码

package com.ces.sys.controller;

import java.io.File;
import java.io.IOException;
import java.util.ArrayList;
import java.util.Date;
import java.util.List;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.springframework.stereotype.Controller;
import org.springframework.web.multipart.MultipartFile;
import org.springframework.web.multipart.MultipartHttpServletRequest;

import com.ces.sys.service.SysOrgDepManager;
import com.common.base.BaseSpringController;

@Controller  
public class UploadController extends BaseSpringController{
	
	    private SysOrgDepManager sysOrgDepManager;
	
	    //@RequestMapping(value="/fildUpload.do", method=RequestMethod.POST)
	    public void fileUpload(HttpServletRequest request,HttpServletResponse response) throws IllegalStateException, IOException{
	    	 //ModelAndView view = new ModelAndView("/pc/sys/zzjg/userForm");
	    	
	    	 String orgname = request.getParameter("orgname");
	    	 orgname = new String(orgname.getBytes("ISO8859-1"),"UTF-8");
	   	     System.out.println(orgname);	
	   	     
	    	//转型为MultipartHttpRequest(重点的所在)  
	         MultipartHttpServletRequest multipartRequest  =  (MultipartHttpServletRequest) request;  
	         //  获得第1张图片（根据前台的name名称得到上传的文件）   
	         MultipartFile imgFile1  =  multipartRequest.getFile("imgFile");  
	          
	         //定义一个数组，用于保存可上传的文件类型  
	         List fileTypes = new ArrayList();  
	         fileTypes.add("jpg");  
	         fileTypes.add("jpeg");  
	         fileTypes.add("bmp");  
	         fileTypes.add("gif");  
	           
	         //保存第一张图片  
	         if(!(imgFile1.getOriginalFilename() ==null || "".equals(imgFile1.getOriginalFilename()))) {  
	       /*下面调用的方法，主要是用来检测上传的文件是否属于允许上传的类型范围内，及根据传入的路径名 
	        *自动创建文件夹和文件名，返回的File文件我们可以用来做其它的使用，如得到保存后的文件名路径等  
	        */  
	             File file1 = this.getFile(imgFile1, fileTypes,orgname);  	             
	         }
	   
	         outputJsonString("1", "上传成功", response);
	}
	    
	    public File getFile(MultipartFile imgFile,List fileTypes,String orgname) {  
	        String fileName = imgFile.getOriginalFilename();  
	        //获取上传文件类型的扩展名,先得到.的位置，再截取从.的下一个位置到文件的最后，最后得到扩展名  
	         String ext = fileName.substring(fileName.lastIndexOf(".")+1,fileName.length());  
	         //对扩展名进行小写转换  
	         ext = ext.toLowerCase();  
	           
	         File file = null;  
	         if(fileTypes.contains(ext)) {                      //如果扩展名属于允许上传的类型，则创建文件  
	             file = this.creatFolder(fileName);  
	             try {  
	                imgFile.transferTo(file); //保存上传的文件
	                System.out.println(file.toString());
	                boolean bo = sysOrgDepManager.insertPictureAddress(orgname,file.toString());
	            } catch (IllegalStateException e) {  
	                e.printStackTrace();  
	            } catch (IOException e) {  
	                e.printStackTrace();  
	            }  
	         }  
	         return file;  
	    } 
	    private File creatFolder(String fileName) {  
	              File file = null; 
	             fileName = (new Date()).getTime()+"_"+fileName;
	             File secondFolder = new File("E:/upload/");  
	             if(secondFolder.exists()) {                        //如果文件夹存在，则创建文件  
	                 file = new File(secondFolder,fileName);  
	             }else {                                            //如果文件夹不存在，则创建文件夹  
	                 secondFolder.mkdir();  
	                 file = new File(secondFolder,fileName);        //创建完文件夹后，再合建文件  
	             } ;  
	         return file;  
	    }	    
	    
}

```
带参数需要修改ajaxfileupload.js
