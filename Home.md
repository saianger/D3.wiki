Welcome to the D3 wiki!

##Basics:
d3.select('#chart .item:nth-child(3)').remove()  
d3.select('.item').append('div').html('\<strong\>selection\</strong\>')  
d3.selectAll('.item').attr('class','highlight')  
d3.selectAll('.item:nth-child(3)').classed({'highlight':true, 'item':false,'bigger':true})  
d3.selectAll('.item:nth-child(3)')
  .style({
    'background': '#268BD2',
    'padding': '10px',
    'margin' : '5px',
    'color' : '#EEE8D5'
  })  