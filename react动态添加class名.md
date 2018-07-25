假如this.props.bgColor = addBtn3  
  
<h1 className={["title", this.props.bgColor].join(' ')}> 
  
如果不用.join(' ')拼接字符串，会出现class="title,addBtn3"