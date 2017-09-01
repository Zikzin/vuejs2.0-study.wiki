## 什么是全局API？
- 全局API并不在构造器里，而是先声明全局变量或者直接在Vue上定义一些新功能，Vue内置了一些全局API，比如我们今天要学习的指令Vue.directive。说的简单些就是，在构造器外部用Vue提供给我们的API函数来定义新的功能。

### 一、Vue.directive自定义指令
- 1、案例：
   - 学习了内部指令，我们也可以定义一些属于自己的指令，比如我们要定义一个v-jspang的指令，作用就是让文字变成绿色。
   - 在自定义指令前我们写一个小功能，在页面上有一个数字为10，数字的下面有一个按钮，我们每点击一次按钮后，数字加1.
   - 写好了这个功能，我们现在就自己定义一个全局的指令。我们这里使用Vue.directive( );  
   
  `Vue.directive('jspang',function(el,binding,vnode){`

        `el.style='color:'+binding.value;`

  `});`

    - 可以看到数字已经变成了绿色，说明自定义指令起到了作用。可能您看这个代码还是有些不明白的，比如传入的三个参数到底是什么。
    - 自定义指令中传递的三个参数：（1）el: 指令所绑定的元素，可以用来直接操作DOM。 （2）binding:  一个对象，包含指令的很多信息。包含有value、expression等方法。  （3）vnode: Vue编译生成的虚拟节点。

- 2、自定义指令的生命周期：
   - 自定义指令有五个生命周期（也叫钩子函数），分别是：bind、inserted、update、componentUpdated、unbind
   - bind:只调用一次，指令第一次绑定到元素时调用，用这个钩子函数可以定义一个绑定时执行一次的初始化动作。
   - inserted:被绑定元素插入父节点时调用（父节点存在即可调用，不必存在于document中）。
   - update:被绑定于元素所在的模板更新时调用，而无论绑定值是否变化。通过比较更新前后的绑定值，可以忽略不必要的模板更新。
   - componentUpdated:被绑定元素所在模板完成一次更新周期时调用。
   - unbind:只调用一次，指令与元素解绑时调用。

`bind:function(){//被绑定`

     `console.log('1 - bind');`

`},`

`inserted:function(){//绑定到节点`

      `console.log('2 - inserted');`

`},`

`update:function(){//组件更新`

      `console.log('3 - update');`

`},`

`componentUpdated:function(){//组件更新完成`

      `console.log('4 - componentUpdated');`

`},`

`unbind:function(){//解绑`

      `console.log('1 - bind');`

`}`




