
`
data: {
  flag: false
},
updated() {
  if (!this.flag) {
      this.scrollToEnd();
      this.flag = true
    }      
},
methods: {
    scrollToEnd: function() {    	
      var container = this.$el.querySelector("#container");
      console.log(container.scrollHeight)
      container.scrollTop = container.scrollHeight;
    }
}
`