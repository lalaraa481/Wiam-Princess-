// Build the shoreline at several distances. Each stand has its own waterline.
const W=1080,H=1296,level=912
let state=582031
function rng(){
 state=(Math.imul(state,1664525)+1013904223)>>>0
 return state/4294967296
}
const {sin,cos,exp,pow,abs,floor,min,max,PI}=Math
const between=(a,b)=>a+(b-a)*rng()
const ramps=Float32Array.from({length:4096},()=>rng()-.5)
function grain(x){
 const n=floor(x),u=x-n
 return ramps[n&4095]+(ramps[(n+1)&4095]-ramps[n&4095])*u*u*(3-2*u)
}
function rough(x){
 return grain(x)+.46*grain(2.48*x+48)+.19*grain(x*6.7)+.1*grain(x*15.7)
}
function layer(){
 const c=document.createElement('canvas');c.width=W;c.height=H
 return c.getContext('2d')
}
function line(c,x,y,X,Y,w,color){
 c.strokeStyle=color;c.lineWidth=w;c.beginPath();c.moveTo(x,y);c.lineTo(X,Y);c.stroke()
}
function oval(c,x,y,w,h,angle,color){
 c.fillStyle=color;c.beginPath();c.ellipse(x,y,w,h,angle,0,2*PI);c.fill()
}
const rgb=(r,g,b)=>'rgb('+[r,g,b].map(x=>max(0,min(255,Math.round(x)))).join(',')+')'
function mountain(c,points,far){
 // Sweep the crest towards the camera. Slopes face the light above the lake.
 const contour=x=>{
  let i=1
  while(i<points.length-1&&points[i][0]<x)i++
  const [x1,y1]=points[i-1],[x2,y2]=points[i]
  return y1+(x-x1)*(y2-y1)/(x2-x1)
 }
 const phase=far?33:124
 const ridge=x=>contour(x)+17*rough(x*.023+phase)+5*rough(x*.103+phase)

 // Trace snow-filled chutes away from a broken skyline.
 for(let x=0;x<W;x++){
  const peak=ridge(x)+rough(40+x*.12)*9
  for(let y=floor(peak);y<=level;y+=2){
   const h=y-peak
   let u=x+.37*y+18*rough(x*.013+y*.004)
   let a=rough(u*.031+.004*y)
   let b=rough((x-y*.61)*.042+a*.48)
   const snowline=891-25*rough(x*.038)-10*b
   let k=max(0,min(1,(snowline-y)/71))
   const face=.018*(ridge(x+14-h*.18)-ridge(x-14-h*.18))
   const value=max(0,min(1,.38+.64*face+.98*a+.55*b))
   const spur=x-.59*h+16*rough(x*.025-.012*y)
   const rock=rough(.038*spur+26)
   const lee=(ridge(x-24)-ridge(x+24))*.019
   const edge=.57*max(0,1-h/14)
   const facets=.38+.25*lee+.28*face+.23*a+.11*b+.49*rock
   const lit=k*max(0,min(1,facets+edge))*(.49+.55*exp(-.012*h))
   const light=far?rgb(20+96*lit,38+133*lit,67+161*lit):rgb(3+185*lit,9+213*lit,26+240*lit)
   c.fillStyle=light
   c.fillRect(x,y,1,2)
  }
 }
}
function spruce(c,x,base,h,w,depth,face,spread=1){
 const seed=rng()*41,lean=h*between(-.045,.04)
 const trunk=t=>x+lean*(1-t)+.008*h*sin(5*t+seed)
 const top=base-h
 // Secondary tiers sit below the original snow caps, in shadow.
 if(h>=210){
  for(let i=0;i<16;i++){
   const t=.095+i*.051
   const span=w*(.08+pow(t,.80))*(.91+.13*cos(seed+i*1.4))
   for(const f of [-1,1]){
    const y=top+t*h+sin(i*7+f)*.011*h
    const dy=span*(.51+.17*sin(i*3+seed+f))+.012*h
    for(let k=0;k<13;k++){
     const u=k/12,sz=h*(.009+.01*t)*(1-.64*u)
     const X=trunk(t)+f*u*span,Y=y+dy*(u+.21*sin(PI*u))
     line(c,X,Y,X+f*sz*.7,Y+sz*(1.82+.8*cos(k*1.5+i)),sz*1.18,'#081929')
     oval(c,X,Y,sz*1.32,sz*.6,f*.47,'#21384a')
     if(i%3!==0&&k%4!==2)oval(c,X,Y-sz*.57,sz,sz*.38,.27*f,'#5a7f94')
    }
   }
  }
 }
 const dark=rgb(3+depth*9,10+depth*24,20+depth*29)
 const side=rgb(6+depth*14,25+depth*26,35+depth*29)
 c.lineCap='round'
 line(c,x,base,trunk(.03),top+.032*h,max(1,h*.017),dark)
 line(c,trunk(.07),top+.075*h,trunk(0),top,max(1,h*.008),side)
 let t=.012
 while(t<.96){
  const root=trunk(t),y=top+t*h
  const a=pow(t,.8)*(.98+.14*sin(13*t+seed))*(1-.34*max(0,(t-.8)*5))
  const length=(.036+a)*w
  for(const f of [-1,1,0]){
   if(f===0&&rng()<.35)continue
   const s=f||between(-.89,.89)
   const b=length*between(.74,1.21)
   const dx=b*s*spread,dy=b*between(.31,.84)+h*.008
   const size=h*(.007+.018*t)*between(.65,1.37)
   const nx=root+dx,ny=y+dy
   const light=(.56+.45*s*face)*between(.62,1.22)*(1-.48*t)
   const ice=rgb(95+187*light,116+184*light,165+151*light)
   const shadow=rgb(16+42*light,39+65*light,60+84*light)
   if(h<35){
    line(c,root,y,nx,ny,max(.9,size*2.6),dark)
    if(rng()<.55)line(c,root,y-1,nx,ny-1,.7,ice)
    continue
   }
   const tilt=Math.atan2(dy,dx)
   const n=max(3,Math.ceil(b/5))
   const snow=between(.6,1.22)
   for(let j=0;j<=n;j++){
    const u=j/n,xx=root+dx*u,yy=y+dy*(u+.23*sin(PI*u))
    const r=size*(1.1-.69*u)*between(.7,1.31)
    oval(c,xx,yy,r*1.7,r*1.05,tilt,dark)
    const tail=r*between(1.1,2.9)
    line(c,xx,yy,xx+s*tail*.64,yy+tail,max(.85,r*.59),rng()<.25?side:dark)
    if(h>95)line(c,xx+r*s*.2,yy,xx+r*s*1.7,yy+tail*.86,max(.65,r*.21),side)
   }
   for(let j=0;j<=n;j++){
    const u=j/n,xx=root+dx*u,yy=y+dy*(u+.23*sin(PI*u))
    const r=size*(1.02-.57*u)*between(.58,1.24)*snow
    if(rng()<.13)continue
    oval(c,xx,yy-r*.44,r*1.46,r*.95,Math.atan(dy*s/b)*.78,shadow)
    oval(c,xx+s*r*.3,yy-r*.87,r*1.36,r*between(.35,.8),.36*s,ice)
    if(rng()<.45)line(c,xx,yy-r,xx+r*s,yy-r*1.4,max(1,.36*r),rgb(83+133*light,134+118*light,148+110*light))
   }
  }
  t+=between(.042,.069)*(h<68?1.8:1)
 }
}
// Draw into the same terrain and mirrored pass as the distant pines.
// Keep the cottage below the ridgeline and align its two panes to the text grid.
function cottage(c){
 const poly=(color,...pts)=>{
  c.fillStyle=color;c.beginPath();c.moveTo(...pts[0])
  for(const p of pts.slice(1))c.lineTo(...p)
  c.closePath();c.fill()
 }
 oval(c,807,905,99,6,-.018,'#41566a')
 oval(c,806,902,80,4,-.018,'#7796ac')
 poly('#1a1c28',[754,902],[754,868],[786,832],[818,865],[818,902])
 poly('#101621',[818,865],[854,860],[854,898],[818,902])
 c.fillStyle='#0b1421';c.fillRect(827,830,10,24)
 c.fillStyle='#7892ab';c.fillRect(826,829,12,4)
 poly('#344964',[786,828],[826,836],[864,866],[821,869])
 poly('#758eab',[786,827],[830,835],[864,862],[818,862])
 line(c,747,870,785,827,10,'#839cb2')
 line(c,785,827,822,868,9,'#587590')
 line(c,820,868,862,866,5,'#172839')
 const halo=c.createRadialGradient(788,886,6,788,886,36)
 halo.addColorStop(0,'rgba(244,140,53,.59)')
 halo.addColorStop(1,'rgba(230,99,28,0)')
 c.fillStyle=halo;c.fillRect(746,848,82,60)
 c.fillStyle='#ffb652';c.fillRect(777,876,22,20)
 c.fillStyle='#ffdc8b';c.fillRect(780,879,16,14)
 line(c,788,876,788,896,2,'#693817')
 line(c,777,886,799,886,2,'#693817')
 oval(c,788,902,26,3,-.04,'#b88455')
}
// Give added stands a separate seed. Existing trees, shoreline noise
// and stars keep their original positions.
function grove(c,seed,trees){
 const saved=state
 state=seed
 for(const [x,base,h,w,depth,side] of trees){
  spruce(c,x,base,h,w,depth,side)
 }
 state=saved
}
// Extend a few outer boughs, tapering from the trunk to exposed needles.
// These are also the supports for the pockets of snow in Snow.js.
function bough(c,x,y,tipX,tipY,r){
 const side=Math.sign(tipX-x)
 for(let i=0;i<=30;i++){
  const u=i/30
  const X=x+(tipX-x)*u,Y=y+(tipY-y)*(u+.20*sin(u*PI))
  const size=r*(1.15-.7*u)*(.9+.23*cos(i*1.1+x))
  const hang=1.4+.75*sin(i*1.71)
  line(c,X,Y,X+side*size*.75,Y+size*hang,size*.82,'#051326')
  oval(c,X,Y,size*1.05,size*.7,side*.44,'#142a3b')
  if(u<.89)oval(c,X,Y-4,size*1.24,size*.46,side*.41,'#597b91')
  if(u<.73&&cos(i*1.5)>.05)oval(c,X,Y-8,size,size*.34,side*.35,'#afcddd')
 }
}
function winter(){
 const shore=layer(),mirror=layer(),bank=layer(),sky=layer()
 function stand(c,y){
  shore.drawImage(c.canvas,0,0)
  mirror.save();mirror.translate(0,2*y);mirror.scale(1,-1)
  mirror.drawImage(c.canvas,0,0);mirror.restore()
 }
 const range=layer()
 mountain(range,[[-80,816],[285,815],[353,778],[430,822],[485,806],[563,841],[671,773],[704,794],[744,751],[812,827],[900,802],[1170,832]],true)
 mountain(range,[[-80,709],[148,783],[231,729],[315,789],[356,811],[422,794],[446,813],[474,807],[527,849],[612,796],[641,802],[692,732],[711,758],[734,750],[767,778],[798,751],[864,676],[902,732],[917,717],[951,765],[982,782],[1036,747],[1112,786]],false)
 for(let i=0;i<220;i++){
  const x=rng()*W
  const alt=862-27*rough(.016*x+41)
  const k=between(6,35)
  line(range,x,alt,x+between(1,5),alt-k,1.5,'#7c9dae')
 }
 const fog=range.createLinearGradient(0,803,0,891)
 fog.addColorStop(0,'rgba(60,117,156,0)')
 fog.addColorStop(1,'rgba(68,113,152,.42)')
 range.save()
 range.globalCompositeOperation='source-atop';range.fillStyle=fog;range.fillRect(0,798,W,101);range.restore()
 for(let x=0;x<W;x+=1.5){
  const y=level-16-28*rough(x*.009+55)-9*sin(.007*x)
  range.fillStyle='#081725';range.fillRect(x,y,2,level-y+1)
  const tip=between(3,21)
  line(range,x,y,x,y-tip,2.3,'#0a1429')
  if(tip>14)line(range,x,y,x,y-tip*.64,5.1,'#0a162a')
 }
 cottage(range)
 stand(range,level)
 function coast(side,len,base,spec){
  const c=layer()
  const xx=x=>side===1?x:W-x
  const crest=x=>base-(1-Math.pow(x/len,1.35))*(22+13*rough(.022*x+base))
  for(let x=0;x<len;x+=4){
   const h=(1.09-x/len)*between(60,162)
   spruce(c,xx(x),crest(x)+5,h,h*between(.12,.26),.55,side)
  }
  if(side<0){
   grove(c,41560,[
    [939,920,114,22,.45,-1],[967,918,219,39,.34,-1],
    [1040,912,417,85,.15,-1],[1024,911,156,40,.24,-1],
    [1076,917,209,37,.11,-1]
   ])
   bough(c,1042,656,1000,691,10)
  }else{
   grove(c,1804,[
    [26,932,439,72,.35,1],[330,937,312,55,.22,1],
    [405,943,186,34,.37,1],[365,941,98,20,.21,1]
   ])
  }
  if(side===1)bough(c,332,800,364,824,7)
  for(const [x,h,w] of spec)spruce(c,xx(x),crest(x)+8,h,w,.04,side)
  for(let x=0;x<len;x++){
   const y=crest(x),t=1-x/len
   c.fillStyle='#0a1a25';c.fillRect(xx(x),y,1,base+1-y)
   c.fillStyle=rgb(88+42*rough(x*.02),154,169)
   c.fillRect(xx(x),y,1,max(1,(base-y)*(.39+.41*rough(x*.038))))
   if(rng()<.16){
    const r=between(2,15)*(.38+t),b=base-between(1,6)
    oval(c,xx(x),b,r,r*.63,0,'#091722')
    oval(c,xx(x),b-r*.47,r*.86,r*.32,0,'#8cb7c9')
   }
  }
  stand(c,base+1)
 }
 coast(-1,183,922,[[83,49,13],[58,62,17],[17,76,18],[113,35,9]])
 coast(1,448,947,[[370,81,16],[283,133,31],[268,96,25],[218,207,36],[177,175,25],[181,281,44],[120,184,29],[302,153,27],[338,56,13],[417,34,8]])
 // Snow accumulated on long drooping branches. Keep gaps between crowns.
 spruce(bank,-72,1034,815,168,0,1)
 spruce(bank,220,1015,439,76,.12,1,1.14)
 spruce(bank,74,1049,679,123,0,1,1.11)
 bough(bank,76,536,155,578,12)
 bough(bank,77,439,137,470,9)
 bough(bank,220,711,283,745,10)
 spruce(bank,160,1039,274,53,0,1)
 spruce(bank,275,1016,214,39,.18,1)
 spruce(bank,-6,1065,451,72,0,1)
 // Keep the lower bough in front of the smaller trees on the near bank.
 bough(bank,76,795,snowTip.x,snowTip.y,17)
 const ridge=new Float32Array(W)
 function drifts(side,start,fall,seed){
  for(let i=0;i<W;i++){
   let x=side===1?i:W-i
   const z=start+fall*i+64*rough(i*.008+seed)+14*rough(i*.034+seed)
   ridge[x]=z
   const q=start+fall*i+64*rough(i*.008+seed-.08)
   if(z>H+100)continue
   const y=z
   for(let j=0;j<H+2-z;j+=2){
     const grain=rough(.024*i+j*.011)*.07
     const v=max(.035,min(1,.16+.66*exp(-j*.022)+grain+.003*(z-q)+.13*rough(i*.013+y*.03+seed)+.13*rough(i*.004+j*.009)))
     bank.fillStyle=rgb(8+171*v,19+208*v,34+226*v)
     bank.fillRect(x,y+j,1,2)
   }
  }
 }
 // Reflected tips are clipped by the projecting snow bank.
 mirror.save();mirror.translate(0,2136);mirror.scale(1,-1)
 mirror.drawImage(bank.canvas,0,0);mirror.restore()
 drifts(1,992,.46,19)
 // A few partially submerged stones under the near overhang.
 for(const [x,y,r] of [[415,1156,23],[321,1110,42],[478,1211,39],[192,1091,31],[51,1055,55],[388,1165,10],[563,1248,17],[607,1254,9]]){
  oval(bank,x,y,r,r*.47,-.09,'#0b1627')
  oval(bank,x,y-r*.29,r*.9,r*.27,-.09,'#8bbcd6')
 }
 for(let j=0;j<2;j++){
   const x=j?66:318, y=j?1064:1179
   for(let i=0;i<17;i++){
    const len=between(14,82)
    let a=x+between(-15,15), b=y+between(-4,6)
    let dx=between(-.77,.77)
    line(bank,a,b,a+len*dx,b-len,between(1,3),'#060e18')
    if(rng()<.54)line(bank,a+len*.53*dx,b-len*.53,a+len*dx+8,b-len+7,2.2,'#112439')
   }
 }
 const stars=new Uint8Array(135*108*4)
 function pin(x,y,mag){
   stars[4*(135*y+x)]=Math.round(mag*255)
 }
 for(let i=0;i<435;i++)pin(floor(135*rng()),floor(70*rng()),.08+.92*pow(rng(),2.7))
 return [shore,mirror,bank,stars,ridge]
}
