https://blog.csdn.net/qq_19551571/article/details/49976961

$.ajax({
        async: false,  //解决问题 变成同步
        url:"clinic/gexingSet.htmls",  
        data:data,
        dataType:"json",
        type:"post",
        cache:false,
        success:function(result){
            
            if(result==1){
                forward=true;
            }else{
                
                $(".myModal-click").trigger("click");
                forward=false;
            }
        }
        
    });