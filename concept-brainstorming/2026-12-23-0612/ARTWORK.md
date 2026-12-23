# Avulsion

*Pen plot in three inks on ivory cotton paper. A3 portrait, 297 × 420 mm.*

![preview](preview.png)

## Artist statement

When a river shifts slowly, the law lets the boundary move with it: lose a
foot of bank to the current and you have simply lost it. That is *accretion*.
When a river jumps its bed overnight, the law refuses to follow. The boundary
stays where the water used to be. That is *avulsion*. It is why Carter Lake,
Iowa sits on the Nebraska side of the Missouri.

This is a survey sheet of that morning after. The river enters from the top,
fails to take its bend, and goes straight on through the farms. Fields crack
along the current, slide, and end up as rafts of furrow and orchard. To the
left, the old bed winds on, bend after bend, with nothing in it.

Everything in red is legally true and physically absurd: a county line down
the middle of a dry channel, and the corners of parcels whose land has left,
still ruled across moving water.

Why this survived the cull: the emptiest shape on the sheet is the one the
river abandoned, and it is the calmest. The violence is all on the other side.
A version with many blank fields looked lighter, but the old bed stopped being
special. Working nearly every field gave the silence back to it.

The red parcels are not decoration. They are the same field map, from the same
seed, generated without the flood.

## Materials

| | |
|---|---|
| Paper | A3 hot-press cotton, about 300 gsm, natural/ivory white (`#f3ecdc`). It must be smooth: the orchard dots are tiny. |
| Land | Sakura Pigma Micron 01 (0.25 mm), Sepia, `#33271f`. Have a spare: this layer is about 109 m of line. |
| Water | Sakura Pigma Micron 05 (0.45 mm), Blue, aiming for `#1f5f8b`. If yours is brighter, use a duller steel or Prussian blue pigment liner of the same width. |
| Boundary | Sakura Pigma Micron 05 (0.45 mm), Red, `#d3202c` |
| Mount | Archival hinges, 8-ply cotton mat board, dark walnut or stained-oak frame |

## Process

1. Tape the A3 sheet portrait at all four corners. It stays down for all three
   passes. Every SVG shares one 297 × 420 mm page and origin, so registration
   is just not moving the paper. Re-zero each pen at the same point, and check
   the pen offset on scrap first.
2. **Water:** plot `artwork-layer-1-water.svg` in blue. Leave 10 minutes.
3. **Land:** plot `artwork-layer-2-land.svg` in sepia. This is the long one,
   about 24,600 strokes, many of them dots. Use light pressure and a moderate
   speed. The darkest fields are fine open texture and should not close up to
   solid; change the pen if its line starts to widen. Leave 30 minutes.
4. **Boundary:** plot `artwork-layer-3-deed.svg` in red, last, so the law sits
   on top of everything, including the water.
5. Leave overnight. Do not trim: the wide ivory border is part of the sheet.
6. In pencil under the frame line: title at left, edition and signature at
   right. No legend, no north arrow.
7. Float-mount with 15 mm of mat visible around the sheet.

`artwork.svg` is all three layers together, for viewing.

## Plot settings

A3 portrait, 22 mm margin to the frame line. Pens: land 0.25 mm, water and
boundary 0.45 mm.

| Layer | Strokes | Pen down | Pen up |
|---|---|---|---|
| Water | 277 | 5.0 m | 1.2 m |
| Land | 24,633 | 109.2 m | 18.4 m |
| Boundary | 186 | 0.6 m | 0.9 m |

## Reproduction

Land seed **11**, river seed **5**; every other setting is a default in the
script. After `pnpm install && pnpm build`, save the script as `avulsion.mjs`
and run from the repo root (the output folder must exist):

```sh
node avulsion.mjs --out <folder>
node scripts/svg-to-png.mjs <folder>/artwork.svg <folder>/preview.png --width 1800
```

It uses only the public core API: `simulateMeander` for the old course,
`generateImpactGrid` twice (once struck by the new course, once untouched),
and the shared mask and hold-off helpers. The new course, the water filaments
and the bend in the field boundaries are composed in the script.

```js
import {writeFileSync} from 'node:fs';
const core=await import(process.cwd()+'/packages/core/dist/index.js');
const {generateImpactGrid,simulateMeander,createNoise,buildCoverageMask,clipLinesToMask,traceMaskOutline,holdOffLines,toSVG,orderPlot,measurePenTravel}=core;
const arg=(k,d)=>{const i=process.argv.indexOf('--'+k);return i<0?d:(isNaN(+process.argv[i+1])?process.argv[i+1]:+process.argv[i+1])};
const P=3,W=297*P,H=420*P,M=arg('margin',22)*P,pen=arg('pen',.3)*P;
const seed=arg('seed',11),rs=arg('river',5),out=arg('out','.');
const RW=arg('rw',12)*P; // river width
// ---- old river
const ch=simulateMeander({x0:M,y0:M,x1:W-M,y1:H-M,angle:Math.PI/2+arg('ang',.12),channelWidth:RW,valleyHalf:arg('valley',62)*P,ds:RW*.35,iterations:arg('iter',250),rate:arg('rate',0.1),lag:RW*arg('lag',2.6),jitter:.35,cutoffDist:RW*1.35,snapshots:4,endTaper:RW*3,overhang:RW*5},createNoise(rs)).channel
 .map(p=>({x:p.x+arg('ox',-20)*P,y:p.y}));
// breach = the river point nearest the wanted height
const by=M+(H-2*M)*arg('breach',0.34);
let bi=0;for(let i=0;i<ch.length;i++)if(ch[i].y<by)bi=i; 
const B=ch[bi],B0=ch[bi-4];
const upper=ch.slice(0,bi+1),lower=ch.slice(bi+1);
let tx=B.x-B0.x,ty=B.y-B0.y;const tl=Math.hypot(tx,ty);tx/=tl;ty/=tl;
const E={x:arg('ex',.8)*W,y:H+30*P};
const bez=[],bez0=[];const c1={x:B.x+tx*arg('k1',40)*P,y:B.y+ty*arg('k1',40)*P},c2={x:E.x+arg('c2x',10)*P,y:E.y-arg('k2',130)*P};
const N=90;for(let i=0;i<=N;i++){const t=i/N,u=1-t;bez0.push({x:u*u*u*B.x+3*u*u*t*c1.x+3*u*t*t*c2.x+t*t*t*E.x,y:u*u*u*B.y+3*u*u*t*c1.y+3*u*t*t*c2.y+t*t*t*E.y});}
{const a=arg('sin',7)*P,cyc=arg('cyc',1.5);for(let i=0;i<=N;i++){const t=i/N,q=bez0[Math.max(0,i-1)],r=bez0[Math.min(N,i+1)],d=Math.hypot(r.x-q.x,r.y-q.y);const o=a*Math.sin(t*Math.PI*2*cyc)*Math.min(1,t*2.5);bez.push({x:bez0[i].x-(r.y-q.y)/d*o,y:bez0[i].y+(r.x-q.x)/d*o});}}
// speed: points spaced wide at the breach, closing downstream
const path=[];for(let i=0;i<bez.length;){path.push(bez[i]);i+=i<30?5:i<60?3:2;}
const wet=[...upper,...bez.slice(1)];
// ---- land
const base={width:W,height:H,margin:M-14*P,seed,region:'full',layout:arg('layout','mosaic'),cellSize:arg('cell',17)*P,granularity:arg('gran',.55),sizeVariation:.45,positionJitter:arg('pj',0),rotationJitter:arg('rj',0),gap:arg('gap',.05),penWidth:pen,inks:1,inkPath:false,wobble:0,fill:arg('fill',0.88),toneRange:arg('tone',0.7),fillStyle:arg('style','texture')};
const broken=generateImpactGrid({...base,impactPath:path,impactRadius:arg('rad',42)*P,energy:arg('energy',.7),focus:arg('focus',.2),drift:arg('drift',.6),impactStrength:0,shatter:arg('shatter',.8),scatter:arg('scatter',.35),debris:arg('debris',.3),crush:arg('crush',.6),sweep:arg('sweep',.7),paneStress:arg('stress',.35)}).lines;
const deed=generateImpactGrid({...base,fillStyle:'none',fill:0}).lines;
// ---- country warp: boundaries bend with the land; same field for every layer
const n1=createNoise(seed+101),n2=createNoise(seed+202),wa=arg('warp',7)*P,wl=arg('wl',120)*P;
const wp=p=>({x:p.x+wa*n1.noise2D(p.x/wl,p.y/wl),y:p.y+wa*n2.noise2D(p.x/wl,p.y/wl)});
const dens=(pts,st=6)=>{const o=[pts[0]];for(let i=1;i<pts.length;i++){const a=pts[i-1],b=pts[i],n=Math.max(1,Math.ceil(Math.hypot(b.x-a.x,b.y-a.y)/st));for(let k=1;k<=n;k++)o.push({x:a.x+(b.x-a.x)*k/n,y:a.y+(b.y-a.y)*k/n});}return o;};
const warp=(ls,layer)=>ls.map(l=>({points:dens(l.points).map(wp),pen:'fine',layer}));
const L=(pts,layer)=>({points:pts,pen:'fine',layer});
const frame=[{x:M,y:M},{x:W-M,y:M},{x:W-M,y:H-M},{x:M,y:H-M},{x:M,y:M}];
// frame clip
const clipF=(ls,pad=0)=>{const r=[];const ins=p=>p.x>=M+pad&&p.x<=W-M-pad&&p.y>=M+pad&&p.y<=H-M-pad;for(const l of ls){let c=[];const d=dens(l.points,1.5);if(d.every(ins)){r.push(l);continue;}for(const p of d){if(ins(p))c.push(p);else{if(c.length>2)r.push({...l,points:c});c=[];}}if(c.length>2)r.push({...l,points:c});}return r;};
const mask=(ln,r)=>buildCoverageMask(ln.map(p=>L(dens(p,2),'m')),W,H,{radiusPx:r,cellPx:1});
const oldM=mask([ch],RW/2+1.2*P), wetM=mask([wet],RW/2), upM=mask([upper],RW/2+1.2*P);
let land=warp(broken,'land');
land=clipLinesToMask(land,oldM,{mode:'outside',minKeepPx:.4});
land=clipF(land,arg('pad',0)*P);
// ---- water: broken filaments parallel to the course, held off what floats in it
const wn=createNoise(seed+303);
const water=[];const wl0=dens(wet,3);const nl=arg('nl',23);
const upLen=dens(upper,3).length,FW=arg('fw',36)*P,hw=i=>{const t=Math.min(1,Math.max(0,(i-upLen)/arg('ramp',60)));return (RW+(FW-RW)*t*t*(3-2*t))/2;};
const nor=wl0.map((p,i)=>{const a=wl0[Math.max(0,i-4)],b=wl0[Math.min(wl0.length-1,i+4)],d=Math.hypot(b.x-a.x,b.y-a.y)||1;return{x:-(b.y-a.y)/d,y:(b.x-a.x)/d};});
for(let k=0;k<nl;k++){const f=(k/(nl-1)*2-1);let c=[];for(let i=0;i<wl0.length;i++){
 const edge=Math.abs(f)>.99,dry=(hw(i)*2-RW)/(FW-RW+1e-6);const brk=edge&&dry<.05?1:wn.noise2D(i*3/(70),k*7.3)+arg('wet',.55)-dry*arg('thin',0.35)*Math.abs(f)**2;const j=wn.noise2D(i*3/90,k*3.1+50)*.5*P;
 const off=f*(hw(i)-.4*P)+(edge?0:j*(1+dry));const p={x:wl0[i].x+nor[i].x*off,y:wl0[i].y+nor[i].y*off};
 if(brk>0)c.push(p);else{if(c.length>6)water.push(L(c,'water'));c=[];}}
 if(c.length>6)water.push(L(c,'water'));}
let wat=clipF(water,.5*P);
wat=holdOffLines(wat,land,arg('halo',1.1)*P);
wat=wat.filter(l=>{let s=0;for(let i=1;i<l.points.length;i++)s+=Math.hypot(l.points[i].x-l.points[i-1].x,l.points[i].y-l.points[i-1].y);return s>2.5*P;});
// ---- old bed bank lines below the breach
let banks=traceMaskOutline(oldM,{smoothIterations:40}).map(l=>L(l.points??l,'land'));
banks=clipLinesToMask(banks,wetM,{mode:'outside'});banks=clipLinesToMask(banks,mask([bez.slice(4)],FW/2+1*P),{mode:'outside',minKeepPx:8*P});banks=clipF(banks,0);
// ---- deed: legal boundary, dashed. Old mid-channel, and every parcel line in the damage corridor
const dash=(l,on,off)=>{const d=dens(l.points,1);const r=[];let c=[],s=0,q=d[0];for(const p of d){s+=Math.hypot(p.x-q.x,p.y-q.y);q=p;if(s%(on+off)<on)c.push(p);else{if(c.length>2)r.push({...l,points:c});c=[];}}if(c.length>2)r.push({...l,points:c});return r;};
let dd=warp(deed,'deed');
dd=clipLinesToMask(dd,mask([bez],arg('drad',19)*P),{mode:'inside'});
dd=clipLinesToMask(dd,oldM,{mode:'outside'});
dd=holdOffLines(dd,land,.6*P);
{const kept=[];for(const l of dd)kept.push(...holdOffLines([l],kept,1.1*P));dd=kept.filter(l=>{let s=0;for(let i=1;i<l.points.length;i++)s+=Math.hypot(l.points[i].x-l.points[i-1].x,l.points[i].y-l.points[i-1].y);return s>9*P;});}
dd=[...dd.flatMap(l=>dash(l,2.4*P,1.3*P)),...dash(L(lower,'deed'),5*P,1.6*P)];
dd=clipF(dd,1.5*P);
const fr=[L(frame,'land')];
// drop oversampled points (max deviation 0.02 mm)
const rdp=(p,e=.06)=>{if(p.length<3)return p;const keep=new Uint8Array(p.length);keep[0]=keep[p.length-1]=1;const st=[[0,p.length-1]];while(st.length){const [a,b]=st.pop();const dx=p[b].x-p[a].x,dy=p[b].y-p[a].y,L2=dx*dx+dy*dy;let m=0,k=-1;for(let i=a+1;i<b;i++){const t=L2?Math.max(0,Math.min(1,((p[i].x-p[a].x)*dx+(p[i].y-p[a].y)*dy)/L2)):0;const d=Math.hypot(p[i].x-p[a].x-t*dx,p[i].y-p[a].y-t*dy);if(d>m){m=d;k=i;}}if(m>e){keep[k]=1;st.push([a,k],[k,b]);}}return p.filter((_,i)=>keep[i]);};
// toSVG smooths through sparse points: pin both sides of every real corner so shards stay sharp
const pin=p=>{const o=[];for(let i=0;i<p.length;i++){const a=p[i-1],c=p[i],b=p[i+1];if(!a||!b){o.push(c);continue;}const u=Math.hypot(c.x-a.x,c.y-a.y),v=Math.hypot(b.x-c.x,b.y-c.y);const cos=((c.x-a.x)*(b.x-c.x)+(c.y-a.y)*(b.y-c.y))/(u*v||1);if(cos>.94){o.push(c);continue;}const e=.25;if(u>4*e)o.push({x:c.x+(a.x-c.x)*e/u,y:c.y+(a.y-c.y)*e/u});o.push(c);if(v>4*e)o.push({x:c.x+(b.x-c.x)*e/v,y:c.y+(b.y-c.y)*e/v});}return o;};
const thin=ls=>ls.map(l=>({...l,points:pin(rdp(l.points))}));
wat=thin(wat);land=thin(land);banks=thin(banks);dd=thin(dd);
const lay={water:orderPlot({lines:wat,width:W,height:H}).lines,land:orderPlot({lines:[...land,...banks,...fr],width:W,height:H}).lines,deed:orderPlot({lines:dd,width:W,height:H}).lines};
const col={water:arg('cw','#1f5f8b'),land:arg('cl','#33271f'),deed:arg('cd','#d3202c')},paper=arg('paper','#f3ecdc');
const wid={water:arg('pw',.45)*P,land:arg('pl',.25)*P,deed:arg('pd',.45)*P};
const base2={strokeWidth:pen,includeBackground:true,backgroundColor:paper,physicalWidth:'297mm',physicalHeight:'420mm'};
const tag=arg('tag','artwork');
writeFileSync(`${out}/${tag}.svg`,toSVG({lines:[...lay.water,...lay.land,...lay.deed],width:W,height:H,seed},{...base2,layerColors:col,layerWidths:wid,preserveLayerOrder:true,optimizePaths:false}));
if(arg('split',1))Object.entries(lay).forEach(([k,ls],i)=>writeFileSync(`${out}/artwork-layer-${i+1}-${k}.svg`,toSVG({lines:ls,width:W,height:H,seed},{...base2,includeBackground:false,strokeColor:col[k],strokeWidth:wid[k],optimizePaths:false})));
for(const [k,ls] of Object.entries(lay)){let d=0;for(const l of ls)for(let i=1;i<l.points.length;i++)d+=Math.hypot(l.points[i].x-l.points[i-1].x,l.points[i].y-l.points[i-1].y);console.log(tag,k,ls.length,'strokes',(d/P/1000).toFixed(1)+'m down',(measurePenTravel({lines:ls})/P/1000).toFixed(1)+'m up');}
```

## Wishes

- A CLI command for `impact-grid` that accepts a path file.
- A field-map layout for `impact-grid`: parcels that are not all rectangles,
  with lanes, that can grow up to an existing river.
- The pre-impact outline of each displaced piece, so "where it was" and "where
  it is" need no second run.
- Flow lines along any centreline with varying width. `meander` only draws
  them for its own channel.
