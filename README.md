# Schedule-
Daily schedule 
<!DOCTYPE html>
<html lang="en" class="dark"><head><script data-bard-client-injected="true">
  document.addEventListener('input', (event) => {
    if (event.target && (event.target.isContentEditable || event.target.hasAttribute('contenteditable'))) {
      const clonedDoc = document.cloneNode(true);
      const injectedScripts = clonedDoc.querySelectorAll('[data-bard-client-injected="true"]');
      injectedScripts.forEach(el => el.remove());
      window.parent.postMessage({
        type: 'inlineEdit',
        html: '<!DOCTYPE html>\n' + clonedDoc.documentElement.outerHTML
      }, '*');
    }
  });
</script><script data-bard-client-injected="true">(function(){'use strict';window.addEventListener("message",a=>{a.data&&a.data.type==="SUPPLEMENTAL_DATA_UPDATE"&&window.dispatchEvent(new CustomEvent("supplementaldataupdate",{detail:a.data.data}))});}).call(this);
</script><script data-bard-client-injected="true">(function(){'use strict';var k=typeof Object.defineProperties=="function"?Object.defineProperty:function(a,b,d){if(a==Array.prototype||a==Object.prototype)return a;a[b]=d.value;return a};function m(a){a=["object"==typeof globalThis&&globalThis,a,"object"==typeof window&&window,"object"==typeof self&&self,"object"==typeof global&&global];for(var b=0;b<a.length;++b){var d=a[b];if(d&&d.Math==Math)return d}throw Error("Cannot find global object");}var q=m(this);
function r(a,b){if(b)a:{var d=q;a=a.split(".");for(var c=0;c<a.length-1;c++){var e=a[c];if(!(e in d))break a;d=d[e]}a=a[a.length-1];c=d[a];b=b(c);b!=c&&b!=null&&k(d,a,{configurable:!0,writable:!0,value:b})}}function t(a){function b(c){return a.next(c)}function d(c){return a.throw(c)}return new Promise(function(c,e){function f(g){g.done?c(g.value):Promise.resolve(g.value).then(b,d).then(f,e)}f(a.next())})}function u(a){return t(a())}
r("Object.values",function(a){return a?a:function(b){var d=[],c;for(c in b)Object.prototype.hasOwnProperty.call(b,c)&&d.push(b[c]);return d}});r("Array.prototype.includes",function(a){return a?a:function(b,d){var c=this;c instanceof String&&(c=String(c));var e=c.length;d=d||0;for(d<0&&(d=Math.max(d+e,0));d<e;d++){var f=c[d];if(f===b||Object.is(f,b))return!0}return!1}});/*

 MIT License

 Copyright (c) 2017-2023 W.Y.

 Permission is hereby granted, free of charge, to any person obtaining a copy
 of this software and associated documentation files (the "Software"), to deal
 in the Software without restriction, including without limitation the rights
 to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
 copies of the Software, and to permit persons to whom the Software is
 furnished to do so, subject to the following conditions:

 The above copyright notice and this permission notice shall be included in
 all copies or substantial portions of the Software.

 THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
 OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
 SOFTWARE.

*/
function v(a,b){var d=a.style;b.backgroundColor&&(d.backgroundColor=b.backgroundColor);b.width&&(d.width=`${b.width}px`);b.height&&(d.height=`${b.height}px`);var c=b.style;c!=null&&Object.keys(c).forEach(e=>{d[e]=c[e]})};var aa=(()=>{var a=0;return()=>{a+=1;return`u${`0000${(Math.random()*1679616<<0).toString(36)}`.slice(-4)}${a}`}})();function w(a){var b=[];for(let d=0,c=a.length;d<c;d++)b.push(a[d]);return b}let y=null;function z(a={}){return y?y:a.u?y=a.u:y=w(window.getComputedStyle(document.documentElement))}function A(a,b){return(a=(a.ownerDocument.defaultView||window).getComputedStyle(a).getPropertyValue(b))?parseFloat(a.replace("px","")):0}
function B(a,b={}){var d;if(!(d=b.width)){d=A(a,"border-left-width");var c=A(a,"border-right-width");d=a.clientWidth+d+c}(b=b.height)||(b=A(a,"border-top-width"),c=A(a,"border-bottom-width"),b=a.clientHeight+b+c);return{width:d,height:b}}function C(a){return new Promise((b,d)=>{var c=new Image;c.onload=()=>{c.decode().then(()=>{requestAnimationFrame(()=>b(c))})};c.onerror=d;c.crossOrigin="anonymous";c.decoding="async";c.src=a})}
function ba(a){return u(function*(){return Promise.resolve().then(()=>(new XMLSerializer).serializeToString(a)).then(encodeURIComponent).then(b=>`data:image/svg+xml;charset=utf-8,${b}`)})}
function ca(a,b,d){return u(function*(){var c=document.createElementNS("http://www.w3.org/2000/svg","svg"),e=document.createElementNS("http://www.w3.org/2000/svg","foreignObject");c.setAttribute("width",`${b}`);c.setAttribute("height",`${d}`);c.setAttribute("viewBox",`0 0 ${b} ${d}`);e.setAttribute("width","100%");e.setAttribute("height","100%");e.setAttribute("x","0");e.setAttribute("y","0");e.setAttribute("externalResourcesRequired","true");c.appendChild(e);e.appendChild(a);return ba(c)})}
var D=(a,b)=>{if(a instanceof b)return!0;a=Object.getPrototypeOf(a);return a===null?!1:a.constructor.name===b.name||D(a,b)};function da(a,b){return z(b).map(d=>{var c=a.getPropertyValue(d),e=a.getPropertyPriority(d);return`${d}: ${c}${e?" !important":""};`}).join(" ")}
function E(a,b,d,c){a=window.getComputedStyle(a,d);var e=a.getPropertyValue("content");if(e!==""&&e!=="none"){var f=aa();try{b.className=`${b.className} ${f}`}catch(h){return}e=document.createElement("style");var g=e.appendChild;d=`.${f}:${d}`;a.cssText?(c=a.getPropertyValue("content"),c=`${a.cssText} content: '${c.replace(/'|"/g,"")}';`):c=da(a,c);g.call(e,document.createTextNode(`${d}{${c}}`));b.appendChild(e)}};function F(a){return a.search(/^(data:)/)!==-1}function G(a,b,d){return u(function*(){var c=yield fetch(a,b);if(c.status===404)throw Error(`Resource "${c.url}" not found`);var e=yield c.blob();return new Promise((f,g)=>{var h=new FileReader;h.onerror=g;h.onloadend=()=>{try{f(d({v:c,result:h.result}))}catch(l){g(l)}};h.readAsDataURL(e)})})}const H={};function ea(a,b,d){var c=a.replace(/\?.*/,"");d&&(c=a);/ttf|otf|eot|woff2?/i.test(c)&&(c=c.replace(/.*\//,""));return b?`[${b}]${c}`:c}
function I(a,b,d){return u(function*(){var c=ea(a,b,d.F);if(H[c]!=null)return H[c];d.B&&(a+=(/\?/.test(a)?"&":"?")+(new Date).getTime());try{let f=yield G(a,d.l,({v:g,result:h})=>{b||(b=g.headers.get("Content-Type")||"");return h.split(/,/)[1]});var e=`data:${b};base64,${f}`}catch(f){e=d.o||""}return H[c]=e})};const J={R:"application/font-woff",S:"application/font-woff",O:"application/font-truetype",C:"application/vnd.ms-fontobject",J:"image/png",H:"image/jpeg",G:"image/jpeg",D:"image/gif",N:"image/tiff",M:"image/svg+xml",P:"image/webp"};function K(a){return(a=/\.([^./]*?)$/g.exec(a))?a[1]:""};function fa(a){return u(function*(){var b=a.toDataURL();return b==="data:,"?a.cloneNode(!1):C(b)})}function ha(a,b){return u(function*(){if(a.currentSrc){var d=document.createElement("canvas");let c=d.getContext("2d");d.width=a.clientWidth;d.height=a.clientHeight;c==null||c.drawImage(a,0,0,d.width,d.height);d=d.toDataURL();return C(d)}d=a.poster;d=yield I(d,J[K(d).toLowerCase()]||"",b);return C(d)})}
function ia(a,b){return u(function*(){try{let d;if(a==null?0:(d=a.contentDocument)==null?0:d.body)return yield L(a.contentDocument.body,b,!0)}catch(d){}return a.cloneNode(!1)})}function ja(a,b){return u(function*(){return D(a,HTMLCanvasElement)?fa(a):D(a,HTMLVideoElement)?ha(a,b):D(a,HTMLIFrameElement)?ia(a,b):a.cloneNode(a.tagName!=null&&a.tagName.toUpperCase()==="SVG")})}
function ka(a,b,d){return u(function*(){if(b.tagName!=null&&b.tagName.toUpperCase()==="SVG")return b;var c=[];if(a.tagName!=null&&a.tagName.toUpperCase()==="SLOT"&&a.assignedNodes)c=w(a.assignedNodes());else{let e;if(D(a,HTMLIFrameElement)&&((e=a.contentDocument)==null?0:e.body))c=w(a.contentDocument.body.childNodes);else{let f;c=w(((f=a.shadowRoot)!=null?f:a).childNodes)}}if(c.length===0||D(a,HTMLVideoElement))return b;yield c.reduce((e,f)=>e.then(()=>L(f,d)).then(g=>{g&&b.appendChild(g)}),Promise.resolve());
return b})}function la(a,b,d){var c=b.style;if(c){var e=window.getComputedStyle(a);e.cssText?(c.cssText=e.cssText,c.transformOrigin=e.transformOrigin):z(d).forEach(f=>{var g=e.getPropertyValue(f);f==="font-size"&&g.endsWith("px")&&(g=`${Math.floor(parseFloat(g.substring(0,g.length-2)))-.1}px`);D(a,HTMLIFrameElement)&&f==="display"&&g==="inline"&&(g="block");f==="d"&&b.getAttribute("d")&&(g=`path(${b.getAttribute("d")})`);c.setProperty(f,g,e.getPropertyPriority(f))})}}
function ma(a,b){D(a,HTMLSelectElement)&&(b=Array.from(b.children).find(d=>a.value===d.getAttribute("value")))&&b.setAttribute("selected","")}
function na(a,b){return u(function*(){var d=a.querySelectorAll?a.querySelectorAll("use"):[];if(d.length===0)return a;var c={};for(var e=0;e<d.length;e++){var f=d[e].getAttribute("xlink:href");if(f){let g=document.querySelector(f);a.querySelector(f)||!g||c[f]||(c[f]=yield L(g,b,!0))}}d=Object.values(c);if(d.length){c=document.createElementNS("http://www.w3.org/1999/xhtml","svg");c.setAttribute("xmlns","http://www.w3.org/1999/xhtml");c.style.position="absolute";c.style.width="0";c.style.height="0";
c.style.overflow="hidden";c.style.display="none";e=document.createElementNS("http://www.w3.org/1999/xhtml","defs");c.appendChild(e);for(f=0;f<d.length;f++)e.appendChild(d[f]);a.appendChild(c)}return a})}
function L(a,b,d){return u(function*(){return d||!b.filter||b.filter(a)?Promise.resolve(a).then(c=>ja(c,b)).then(c=>ka(a,c,b)).then(c=>{D(c,Element)&&(la(a,c,b),E(a,c,":before",b),E(a,c,":after",b),D(a,HTMLTextAreaElement)&&(c.textContent=a.value),D(a,HTMLInputElement)&&c.setAttribute("value",a.value),ma(a,c));return c}).then(c=>na(c,b)):null})};const M=/url\((['"]?)([^'"]+?)\1\)/g,oa=/url\([^)]+\)\s*format\((["']?)([^"']+)\1\)/g,pa=/src:\s*(?:url\([^)]+\)\s*format\([^)]+\)[,;]\s*)+/g;function qa(a){var b=[];a.replace(M,(d,c,e)=>{b.push(e);return d});return b.filter(d=>!F(d))}
function ra(a,b,d,c){return u(function*(){try{let e=d?(new URL(b,d||void 0)).toString():b,f;f=yield I(e,J[K(b).toLowerCase()]||"",c);return a.replace(new RegExp(`(url\\(['"]?)(${b.replace(/([.*+?^${}()|\[\]\/\\])/g,"\\$1")})(['"]?\\))`,"g"),`$1${f}$3`)}catch(e){}return a})}function sa(a,{K:b}){return b?a.replace(pa,d=>{for(;;){let [c,,e]=oa.exec(d)||[];if(!e)return"";if(e===b)return`src: ${c};`}}):a}
function N(a,b,d){return u(function*(){if(a.search(M)===-1)return a;var c=sa(a,d);return qa(c).reduce((e,f)=>e.then(g=>ra(g,f,b,d)),Promise.resolve(c))})};function O(a,b,d){return u(function*(){var c,e=(c=b.style)==null?void 0:c.getPropertyValue(a);return e?(c=yield N(e,null,d),b.style.setProperty(a,c,b.style.getPropertyPriority(a)),!0):!1})}function ta(a,b){return u(function*(){(yield O("background",a,b))||(yield O("background-image",a,b));(yield O("mask",a,b))||(yield O("-webkit-mask",a,b))||(yield O("mask-image",a,b))||(yield O("-webkit-mask-image",a,b))})}
function ua(a,b){return u(function*(){var d=D(a,HTMLImageElement);if(d&&!F(a.src)||D(a,SVGImageElement)&&!F(a.href.baseVal)){var c=d?a.src:a.href.baseVal,e=yield I(c,J[K(c).toLowerCase()]||"",b);yield new Promise((f,g)=>{a.onload=f;a.onerror=b.h?(...h)=>{try{f(b.h(...h))}catch(l){g(l)}}:g;a.decode&&(a.decode=f);a.loading==="lazy"&&(a.loading="eager");d?(a.srcset="",a.src=e):a.href.baseVal=e})}})}
function va(a,b){return u(function*(){var d=w(a.childNodes).map(c=>P(c,b));yield Promise.all(d).then(()=>a)})}function P(a,b){return u(function*(){D(a,Element)&&(yield ta(a,b),yield ua(a,b),yield va(a,b))})};const Q={};function R(a){return u(function*(){var b=Q[a];if(b!=null)return b;b=yield(yield fetch(a)).text();b={url:a,cssText:b};return Q[a]=b})}function S(a,b){return u(function*(){var d=a.cssText,c=/url\(["']?([^"')]+)["']?\)/g,e=(d.match(/url\([^)]+\)/g)||[]).map(f=>u(function*(){var g=f.replace(c,"$1");g.startsWith("https://")||(g=(new URL(g,a.url)).href);return G(g,b.l,({result:h})=>{d=d.replace(f,`url(${h})`);return[f,h]})}));return Promise.all(e).then(()=>d)})}
function T(a){if(a==null)return[];var b=[];a=a.replace(/(\/\*[\s\S]*?\*\/)/gi,"");for(var d=RegExp("((@.*?keyframes [\\s\\S]*?){([\\s\\S]*?}\\s*?)})","gi");;){var c=d.exec(a);if(c===null)break;b.push(c[0])}a=a.replace(d,"");d=/@import[\s\S]*?url\([^)]*\)[\s\S]*?;/gi;for(c=RegExp("((\\s*?(?:\\/\\*[\\s\\S]*?\\*\\/)?\\s*?@media[\\s\\S]*?){([\\s\\S]*?)}\\s*?})|(([\\s\\S]*?){([\\s\\S]*?)})","gi");;){let e=d.exec(a);if(e===null)if(e=c.exec(a),e===null)break;else d.lastIndex=c.lastIndex;else c.lastIndex=
d.lastIndex;b.push(e[0])}return b}
function wa(a,b){return u(function*(){var d=[],c=[];a.forEach(e=>{if("cssRules"in e)try{w(e.cssRules||[]).forEach((f,g)=>{if(f.type===CSSRule.IMPORT_RULE){let h=g+1;f=R(f.href).then(l=>S(l,b)).then(l=>T(l).forEach(p=>{try{e.insertRule(p,p.startsWith("@import")?h+=1:e.cssRules.length)}catch(x){}})).catch(()=>{});c.push(f)}})}catch(f){let g=a.find(h=>h.href==null)||document.styleSheets[0];e.href!=null&&c.push(R(e.href).then(h=>S(h,b)).then(h=>T(h).forEach(l=>{g.insertRule(l,g.cssRules.length)})).catch(()=>
{}))}});return Promise.all(c).then(()=>{a.forEach(e=>{if("cssRules"in e)try{w(e.cssRules||[]).forEach(f=>{d.push(f)})}catch(f){}});return d})})}function xa(a){return a.filter(b=>b.type===CSSRule.FONT_FACE_RULE).filter(b=>b.style.getPropertyValue("src").search(M)!==-1)}function ya(a,b){return u(function*(){if(a.ownerDocument==null)throw Error("Provided element is not within a Document");var d=yield wa(w(a.ownerDocument.styleSheets),b);return xa(d)})}
function za(a){function b(c){(c.style.fontFamily||getComputedStyle(c).fontFamily).split(",").forEach(e=>{d.add(e.trim().replace(/["']/g,""))});Array.from(c.children).forEach(e=>{e instanceof HTMLElement&&b(e)})}var d=new Set;b(a);return d}function Aa(a,b){return u(function*(){var d=yield ya(a,b),c=za(a);return(yield Promise.all(d.filter(e=>c.has(e.style.fontFamily.trim().replace(/["']/g,""))).map(e=>N(e.cssText,e.parentStyleSheet?e.parentStyleSheet.href:null,b)))).join("\n")})}
function Ba(a,b){return u(function*(){var d=b.m!=null?b.m:b.A?null:yield Aa(a,b);if(d){let c=document.createElement("style");c.appendChild(document.createTextNode(d));a.firstChild?a.insertBefore(c,a.firstChild):a.appendChild(c)}})};function Ca(a,b={}){return u(function*(){var {width:d,height:c}=B(a,b),e=yield L(a,b,!0);yield Ba(e,b);yield P(e,b);v(e,b);return yield ca(e,d,c)})}
function Da(a,b={}){return u(function*(){var {width:d,height:c}=B(a,b),e=yield Ca(a,b);e=yield C(e);var f=document.createElement("canvas"),g=f.getContext("2d"),h=b.I||window.devicePixelRatio||1,l=b.j||d,p=b.i||c;f.width=l*h;f.height=p*h;!b.L&&(f.width>16384||f.height>16384)&&(f.width>16384&&f.height>16384?f.width>f.height?(f.height*=16384/f.width,f.width=16384):(f.width*=16384/f.height,f.height=16384):f.width>16384?(f.height*=16384/f.width,f.width=16384):(f.width*=16384/f.height,f.height=16384));
f.style.width=`${l}`;f.style.height=`${p}`;b.backgroundColor&&(g.fillStyle=b.backgroundColor,g.fillRect(0,0,f.width,f.height));g.drawImage(e,0,0,f.width,f.height);return f})}function Ea(a,b={}){return u(function*(){return(yield Da(a,b)).toDataURL()})};const Fa=["gemini.google.com","corp.google.com","proxy.googlers.com"];function V(a){a=Number(a.replace(/px$/,""));return Number.isFinite(a)?a:0}function W(){return document.body.querySelectorAll('[class*="animate"]').length>0}function X(a,b){var d=document.createElement("canvas");d.width=a;d.height=b;return d.toDataURL("image/png")}const Y=X(1,1);
function Z(a,b){return u(function*(){var d=Math.max(b?b.width:a.offsetWidth,1),c=Math.max(b?b.height:a.offsetHeight,1),e=HTMLCanvasElement.prototype.toDataURL;b&&(HTMLCanvasElement.prototype.toDataURL=function(f,g){var h;if(h=this.isConnected&&a.contains(this)){{let n=this.getBoundingClientRect();if(n.width===0||n.height===0)h=!1;else if(window.getComputedStyle(this).position==="fixed")h=n.bottom>0&&n.top<b.height&&n.right>0&&n.left<b.width;else{h=a.getBoundingClientRect();var l=n.top-h.top,p=n.left-
h.left,x=n.right-h.left;h=n.bottom-h.top>b.scrollTop&&l<b.scrollTop+b.height&&x>b.scrollLeft&&p<b.scrollLeft+b.width}}h=!h}return h?"data:,":e.call(this,f,g)});try{let f=window.getComputedStyle(a),g=b?`${V(f.marginTop)-b.scrollTop}px`:void 0,h=b?`${V(f.marginLeft)-b.scrollLeft}px`:void 0,l=`${Math.max(a.offsetWidth,d)}px`,p,x=`${Math.max(a.offsetHeight,c+((p=b==null?void 0:b.scrollTop)!=null?p:0))}px`;return yield Ea(a,Object.assign({},{width:d,height:c,j:d,i:c},b?{style:{width:l,height:x,marginTop:g,
marginLeft:h,marginBlockStart:g,marginInlineStart:h}}:{},{A:!0,filter:n=>{if(n.tagName==="IMG"){let U=n.getAttribute("src");if(!U||U.trim()===""||n.style.display==="none")return!1}return!0},o:Y,h:()=>Y}))}catch(f){return X(d,c)}finally{HTMLCanvasElement.prototype.toDataURL=e}})}
function Ga(){return u(function*(){var a=document.body.offsetWidth,b=document.body.offsetHeight,d=document.body.cloneNode(!0);d.querySelectorAll('[class*="animate"]').forEach(c=>{c.classList.remove(...Array.from(c.classList).filter(e=>e.startsWith("animate")))});d.style.width=`${a}px`;d.style.height=`${b}px`;return d})}
function Ha(a){return u(function*(){var b={width:window.innerWidth||document.documentElement.clientWidth||document.body.offsetWidth,height:window.innerHeight||document.documentElement.clientHeight||document.body.offsetHeight,scrollTop:window.scrollY||document.documentElement.scrollTop||document.body.scrollTop||0,scrollLeft:window.scrollX||document.documentElement.scrollLeft||document.body.scrollLeft||0},d=document.body;if(W()){let c=yield Ga();d=c;document.body.appendChild(c)}b=yield Z(d,b);W()&&
document.body.removeChild(d);window.parent.postMessage({type:"SEND_SCREENSHOT",image:b,topOffset:0},a.origin)})}function Ia(a){return u(function*(){var b={type:"SEND_SCREENSHOT_FOR_DATA_VISUALIZATION",image:yield Z(document.body),topOffset:0};window.parent.postMessage(b,a.origin)})}window.addEventListener("message",a=>u(function*(){if(Fa.some(d=>a.origin.includes(d))){var b=a.data;b&&(b.type==="MAKE_SCREENSHOT"&&(yield Ha(a)),b.type==="MAKE_SCREENSHOT_FOR_DATA_VISUALIZATION"&&(yield Ia(a)))}}));
})();</script><script data-bard-client-injected="true">
let realOriginalGetUserMedia = null;
if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
  realOriginalGetUserMedia = navigator.mediaDevices.getUserMedia.bind(navigator.mediaDevices);
}

(function() {
  if (navigator.mediaDevices && navigator.mediaDevices.__proto__) {
    try {
      Object.defineProperty(navigator.mediaDevices.__proto__, 'getUserMedia', {
        get: function() {
          return undefined; // Or throw an error
        },
        configurable: false
      });
    } catch (error) {
      console.error("Error defining prototype getter:", error);
    }
  }
})();

(function() {
  const pendingMediaResolvers = {};
  let nextMediaPromiseId = 0;

  function requestMediaPermissions(constraints) {
    const mediaPromiseId = nextMediaPromiseId++;
    const promise = new Promise((resolve, reject) => {
      pendingMediaResolvers[mediaPromiseId] = (granted) => {
        delete pendingMediaResolvers[mediaPromiseId];
        resolve(granted);
      };
    });

    window.parent.postMessage({
      type: 'requestMediaPermission',
      constraints: constraints,
      promiseId: mediaPromiseId,
    }, '*');

    return promise;
  }

  let originalGetUserMedia = realOriginalGetUserMedia;

  function interceptGetUserMedia() {
    if (navigator.mediaDevices) {
      Object.defineProperty(navigator.mediaDevices, 'getUserMedia', {
        value: function(constraints) {
          return requestMediaPermissions(constraints).then((granted) => {
            if (granted) {
              if (originalGetUserMedia) {
                return originalGetUserMedia(constraints);
              } else {
                throw new Error("Original getUserMedia not available.");
              }
            } else {
              throw new DOMException('Permission denied', 'NotAllowedError');
            }
          });
        },
        writable: false,
        configurable: false
      });
    }
  }

  interceptGetUserMedia();

  const observer = new MutationObserver(function(mutationsList, observer) {
    for (const mutation of mutationsList) {
      if (mutation.type === 'reconfigured' && mutation.name === 'getUserMedia' && mutation.object === navigator.mediaDevices) {
        interceptGetUserMedia();
      } else if (mutation.type === 'attributes' && mutation.attributeName === 'getUserMedia' && mutation.target === navigator.mediaDevices) {
        interceptGetUserMedia();
      } else if (mutation.type === 'childList' && mutation.addedNodes) {
        mutation.addedNodes.forEach(node => {
          if (node === navigator.mediaDevices) {
            interceptGetUserMedia();
          }
        });
      }
    }
  });

  function interceptSpeechRecognition() {
    if (!window.SpeechRecognition && !window.webkitSpeechRecognition) {
      return;
    }

    const OriginalSpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;

    const SpeechRecognitionWrapper = function(...args) {
      const recognizer = new OriginalSpeechRecognition(...args);
      const originalStart = recognizer.start.bind(recognizer);

      recognizer.start = function() {
        requestMediaPermissions({ audio: true }).then(granted => {
          if (granted) {
            originalStart();
          } else {
            const errorEvent = new SpeechRecognitionErrorEvent('error');
            errorEvent.error = 'not-allowed'; // This is the standard error for permission denial.
            recognizer.dispatchEvent(errorEvent);
          }
        });
      };

      return recognizer;
    };

    SpeechRecognitionWrapper.prototype = OriginalSpeechRecognition.prototype;
    SpeechRecognitionWrapper.prototype.constructor = SpeechRecognitionWrapper;

    if (window.SpeechRecognition) {
      window.SpeechRecognition = SpeechRecognitionWrapper;
    }
    if (window.webkitSpeechRecognition) {
      window.webkitSpeechRecognition = SpeechRecognitionWrapper;
    }
  }

  interceptSpeechRecognition();

  window.addEventListener('message', function(event) {
    if (event.data) {
      if (event.data.type === 'resolveMediaPermission') {
        const { promiseId, granted } = event.data;
        if (pendingMediaResolvers[promiseId]) {
          pendingMediaResolvers[promiseId](granted);
        }
      }
    }
  });

})();</script><script ws-interception-config="{&quot;parentOrigin&quot;:&quot;https://gemini.google.com&quot;,&quot;proxiedDomains&quot;:[]}" data-bard-client-injected="true">(function(){'use strict';var u=typeof Object.defineProperties=="function"?Object.defineProperty:function(b,d,e){if(b==Array.prototype||b==Object.prototype)return b;b[d]=e.value;return b};function v(b){b=["object"==typeof globalThis&&globalThis,b,"object"==typeof window&&window,"object"==typeof self&&self,"object"==typeof global&&global];for(var d=0;d<b.length;++d){var e=b[d];if(e&&e.Math==Math)return e}throw Error("Cannot find global object");}var w=v(this);
function y(b,d){if(d)a:{var e=w;b=b.split(".");for(var h=0;h<b.length-1;h++){var k=b[h];if(!(k in e))break a;e=e[k]}b=b[b.length-1];h=e[b];d=d(h);d!=h&&d!=null&&u(e,b,{configurable:!0,writable:!0,value:d})}}function z(b){function d(h){return b.next(h)}function e(h){return b.throw(h)}return new Promise(function(h,k){function m(n){n.done?h(n.value):Promise.resolve(n.value).then(d,e).then(m,k)}m(b.next())})}y("globalThis",function(b){return b||w});/*

 Copyright The Closure Library Authors.
 SPDX-License-Identifier: Apache-2.0
*/
function A(b,d){function e(){}e.prototype=d.prototype;b.i=d.prototype;b.prototype=new e;b.prototype.constructor=b;b.h=function(h,k,m){for(var n=Array(arguments.length-2),p=2;p<arguments.length;p++)n[p-2]=arguments[p];return d.prototype[k].apply(h,n)}};function B(b,d,e="*"){function h(a){if(typeof a==="string")return F.encode(a).buffer;if(a instanceof ArrayBuffer)return a.slice(0);if(ArrayBuffer.isView(a))return a.buffer.slice(a.byteOffset,a.byteOffset+a.byteLength);throw Error("Invalid data type");}function k(a){a=h(a);var f={type:"send",data:new Uint8Array(a)},g;(g=r)==null||g.postMessage(f,[a])}function m(){if(!r)throw Error("Data port not captured yet.");r.onmessage=a=>{if(a.data.type==="message"){a=new MessageEvent("message",{data:G.decode(a.data.data)});
let f;(f=c.onmessage)==null||f.call(c,a);c.dispatchEvent(a)}}}function n(){if(!t)throw Error("Control port not captured yet.");t.onmessage=a=>{switch(a.data.type){case "open":l=1;var f=new Event("open"),g;(g=c.onopen)==null||g.call(c,f);c.dispatchEvent(f);q.forEach(H=>{k(H)});q=[];break;case "close":g=a.data;l=3;g=new CloseEvent("close",{code:g.code,reason:g.reason,wasClean:g.wasClean});(f=c.onclose)==null||f.call(c,g);c.dispatchEvent(g);break;case "error":l=3;f=new Event("error");let x;(x=c.onerror)==
null||x.call(c,f);c.dispatchEvent(f)}}}function p(a){return z(function*(){var f=new MessageChannel;t=f.port1;var g=new MessageChannel;r=g.port1;n();m();window.parent.postMessage({type:"websocket_open",portOrdering:["control","data"],url:b,protocols:a||[],connectionId:I},e,[f.port2,g.port2])}())}var c=Reflect.construct(EventTarget,[],new.target);c.CONNECTING=0;c.OPEN=1;c.CLOSING=2;c.CLOSED=3;c.url=b;c.binaryType="arraybuffer";c.protocol="";c.extensions="";var l=0,t=null,r=null,q=[],F=new TextEncoder,
G=new TextDecoder;c.onopen=null;c.onmessage=null;c.onclose=null;c.onerror=null;Object.defineProperty(c,"readyState",{get:()=>l,enumerable:!0,configurable:!0});Object.defineProperty(c,"bufferedAmount",{get:()=>{var a=0;q.forEach(f=>{a+=typeof f==="string"?f.length:f.byteLength});return a},enumerable:!0,configurable:!0});var I=function(){var a;return((a=globalThis.crypto)==null?0:a.randomUUID)?globalThis.crypto.randomUUID():"xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx".replace(/[xy]/g,f=>{var g=Math.random()*
16|0;return(f==="x"?g:g&3|8).toString(16)})}();c.send=a=>{if(l===1)a instanceof Blob?a.arrayBuffer().then(f=>{k(f)}):k(a);else if(l===0)if(typeof a==="string")q.push(a);else if(a instanceof ArrayBuffer||ArrayBuffer.isView(a))q.push(h(a));else throw Error("Sending Blob is not supported before the connection is open.");else console.debug("WebSocket send called in CLOSING or CLOSED state; ignored.")};c.close=(a=1E3,f="")=>{if(l!==2&&l!==3){l=2;a={type:"close",code:a,reason:f,wasClean:a===1E3};var g;
(g=t)==null||g.postMessage(a)}};Promise.resolve().then(()=>p(d));return c}A(B,EventTarget);var C=document.currentScript,D=C==null?void 0:C.getAttribute("ws-interception-config");if(!D)throw Error("WebSocket Interceptor: Missing ws-interception-config attribute in the script tag.");var E=JSON.parse(D);if(!E.parentOrigin||typeof E.parentOrigin!=="string")throw Error("WebSocket Interceptor: Invalid parentOrigin in ws-interception-config");
(function(b){var d=Object.getOwnPropertyDescriptor(window,"WebSocket");if(!d||d.writable||d.configurable)d=Object.assign(function(e,h){try{let k=(new URL(e)).hostname;if(b.proxiedDomains.some(m=>k===m||k.endsWith(`.${m}`)))return new B(e,h,b.parentOrigin)}catch(k){throw window.parent.postMessage({type:"websocket_blocked",url:e,reason:"blocked_invalid_url"},b.parentOrigin),new DOMException(`WebSocket connection to '${e}' is not allowed in Canvas.`,"SecurityError");}window.parent.postMessage({type:"websocket_blocked",
url:e,reason:"blocked_domain_not_allowlisted"},b.parentOrigin);throw new DOMException(`WebSocket connection to '${e}' is not allowed in Canvas.`,"SecurityError");},{CONNECTING:0,OPEN:1,CLOSING:2,CLOSED:3}),Object.defineProperty(window,"WebSocket",{value:d,writable:!1,configurable:!1})})({proxiedDomains:E.proxiedDomains||[],parentOrigin:E.parentOrigin});}).call(this);
</script><script data-bard-client-injected="true">((function(modelInformation) {
  const originalFetch = window.fetch;
  // TODO: b/421908508 - Move these out of the script and match all generative AI model calls.
  let googleLlmBaseApiUrls = [
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.textModelName + ':streamGenerateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.textModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageModelName + ':predict',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageModelName + ':predictLongRunning',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageEditModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageTransformModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.videoModelName + ':predict',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.videoModelName + ':predictLongRunning',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.ttsModelName + ':generateContent',
  ];
  modelInformation.deprecatedTextModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
    );
  });
  modelInformation.deprecatedImageModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':predict',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':predictLongRunning',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });
  modelInformation.deprecatedGenerateImageModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });
  modelInformation.deprecatedImageTransformModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });

  const pendingFetchResolvers = {};
  let nextPromiseId = 0;

  function handleStringInput(input, optionsArgument) {
    const actualUrl = input;
    const fetchCallArgs = [actualUrl, optionsArgument];
    const effectiveOptions = optionsArgument || {};
    const bodyForApiKeyCheck = effectiveOptions.body;
    const bodyForPostMessage = effectiveOptions.body;
    return { actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage };
  }

  function handleRequestInput(input, optionsArgument) {
    const actualUrl = input.url;
    const fetchCallArgs = [input, optionsArgument];
    const effectiveOptions = { method: input.method, headers: new Headers(input.headers) };
    let bodyForApiKeyCheck;
    let bodyForPostMessage;

    if (optionsArgument) {
      if (optionsArgument.method) effectiveOptions.method = optionsArgument.method;
      if (optionsArgument.headers) effectiveOptions.headers = new Headers(optionsArgument.headers);
      if ('body' in optionsArgument) {
        bodyForApiKeyCheck = optionsArgument.body;
        bodyForPostMessage = optionsArgument.body;
      } else {
        bodyForApiKeyCheck = undefined;
        bodyForPostMessage = input.body;
      }
    } else {
      bodyForApiKeyCheck = undefined;
      bodyForPostMessage = input.body;
    }
    return { actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage };
  }

  window.fetch = function(input, optionsArgument) {
    let actualUrl;
    let fetchCallArgs;
    let effectiveOptions = {};
    let bodyForApiKeyCheck;
    let bodyForPostMessage;

    if (typeof input === 'string') {
      ({actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage} = handleStringInput(input, optionsArgument));
    } else if (input instanceof Request) {
      ({actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage} = handleRequestInput(input, optionsArgument));
    } else {
      return originalFetch.apply(window, [input, optionsArgument]);
    }

    effectiveOptions.method = effectiveOptions.method || 'GET';
    if (!effectiveOptions.headers) {
      effectiveOptions.headers = new Headers();
    }


    if (typeof actualUrl === 'string' && googleLlmBaseApiUrls.some((url) => actualUrl.startsWith(url))) {
      let apiKeyIsNull = true;

      const regex = new RegExp("models/([^:]+)");
      const modelNameMatch = actualUrl.match(regex);
      const modelName = modelNameMatch ? modelNameMatch[1] : 'unspecified';


      try {
        const urlObject = new URL(actualUrl);  // Use URL object for robust parsing
        const apiKeyParam = urlObject.searchParams.get('key');
        if (apiKeyParam) {
          apiKeyIsNull = false;
        }
      } catch (e) {
        // Continue checks even if URL parsing fails
      }

      if (apiKeyIsNull && effectiveOptions.headers) {
        const h = new Headers(effectiveOptions.headers);
        const apiKeyHeaderValue = h.get('X-API-Key') || h.get('x-api-key');
        if (apiKeyHeaderValue) {
          apiKeyIsNull = false;
          return originalFetch.apply(window, fetchCallArgs);
        }
      }

      if (apiKeyIsNull && effectiveOptions.method && ['POST', 'PUT', 'PATCH'].includes(effectiveOptions.method.toUpperCase()) && typeof bodyForApiKeyCheck === 'string') {
        try {
          const bodyData = JSON.parse(bodyForApiKeyCheck);
          if (bodyData && bodyData.apiKey) {
            apiKeyIsNull = false;
            return originalFetch.apply(window, fetchCallArgs);
          }
        } catch (e) {
          // Ignore JSON parsing errors
        }
      }

      if(apiKeyIsNull) {
        const promiseId = nextPromiseId++;
        const promise = new Promise((resolve) => {
          pendingFetchResolvers[promiseId] = (resolvedResponse) => {
            delete pendingFetchResolvers[promiseId];
            resolve(resolvedResponse);
          };
        });

        let serializedBodyForPostMessage;
        if (typeof bodyForPostMessage === 'string' || bodyForPostMessage == null) {
            serializedBodyForPostMessage = bodyForPostMessage;
        } else if (bodyForPostMessage instanceof ReadableStream) {
            serializedBodyForPostMessage = null;
        } else {
            try {
                serializedBodyForPostMessage = JSON.stringify(bodyForPostMessage);
            } catch (e) {
                serializedBodyForPostMessage = null;
            }
        }

        const messageOptions = {
            method: effectiveOptions.method,
            headers: Object.fromEntries(new Headers(effectiveOptions.headers).entries()),
            body: serializedBodyForPostMessage
        };

        window.parent.postMessage({
          type: 'requestFetch',
          url: actualUrl,
          modelName: modelName,
          options: messageOptions,
          promiseId: promiseId,
        }, '*');

        return promise;
      }
      return originalFetch.apply(window, fetchCallArgs);
    }
    return originalFetch.apply(window, fetchCallArgs);
  };

  window.addEventListener('message', function(event) {
    if (event.data && event.data.type === 'resolveFetch') {
      const { promiseId, response } = event.data;
      if (pendingFetchResolvers[promiseId]) {
        try {
          const reconstructedResponse = new Response(response.body, {
            status: response.status,
            statusText: response.statusText,
            headers: new Headers(response.headers),
          });
          pendingFetchResolvers[promiseId](reconstructedResponse);
        } catch (error) {
          pendingFetchResolvers[promiseId](new Response(null, { status: 500, statusText: "Interceptor Response Reconstruction Error" }));
        }
      }
    }
  });

}))({"textModelName":"gemini-3.5-flash-lite","imageModelName":"imagen-4.0-generate-001","imageEditModelName":"gemini-3.1-flash-image","imageTransformModelName":"gemini-3-pro-image","videoModelName":"veo-2.0-generate-001","ttsModelName":"gemini-2.5-flash-preview-tts","deprecatedTextModelNames":["gemini-2.0-flash","gemini-2.5-flash","gemini-2.5-flash-preview-04-17","gemini-2.5-flash-preview-05-20","gemini-2.5-flash-preview-09-2025","gemini-3-flash-preview","gemini-3.8-flash"],"deprecatedImageModelNames":["imagen-3.0-generate-001","imagen-3.0-generate-002"],"deprecatedGenerateImageModelNames":["gemini-2.5-flash-image-preview","gemini-2.5-flash-image","gemini-3.1-flash-image-preview"],"deprecatedImageTransformModelNames":["gemini-3-pro-image-preview-11-2025"]})</script><script data-bard-client-injected="true">(function() {
  const OVERLAY_SELECTOR =
    'dialog[open], [role="dialog"], [role="alertdialog"], [role="menu"], [role="listbox"], [role="combobox"]';

  function isVisibleOverlay(element) {
    if (element.closest('[hidden], [aria-hidden="true"], [inert]')) {
      return false;
    }
    if (window.getComputedStyle(element).visibility === 'hidden') {
      return false;
    }
    for (let cur = element; cur; cur = cur.parentElement) {
      if (window.getComputedStyle(cur).display === 'none') {
        return false;
      }
    }
    return true;
  }

  function hasOpenOverlay() {
    const candidates = document.querySelectorAll(OVERLAY_SELECTOR);
    for (let i = 0; i < candidates.length; i++) {
      if (isVisibleOverlay(candidates[i])) {
        return true;
      }
    }
    try {
      if (document.querySelector('[popover]:popover-open')) {
        return true;
      }
    } catch (e) {
      // Ignore engines that do not support :popover-open.
    }
    return false;
  }

  function isNonEmptySearchInput(target) {
    return (
      Boolean(target) &&
      target.tagName === 'INPUT' &&
      typeof target.type === 'string' &&
      target.type.toLowerCase() === 'search' &&
      typeof target.value === 'string' &&
      target.value.length > 0
    );
  }

  function shouldIgnoreEscape(event) {
    return (
      event.key !== 'Escape' ||
      event.altKey ||
      event.ctrlKey ||
      event.metaKey ||
      event.shiftKey ||
      event.isComposing ||
      event.repeat ||
      event.keyCode === 229 ||
      isNonEmptySearchInput(event.target)
    );
  }

  let shouldIgnoreCaptureState = false;

  window.addEventListener(
    'keydown',
    function(event) {
      if (event.key === 'Escape') {
        shouldIgnoreCaptureState =
          hasOpenOverlay() || isNonEmptySearchInput(event.target);
      }
    },
    {capture: true},
  );

  window.addEventListener('keydown', function(event) {
    if (
      shouldIgnoreEscape(event) ||
      event.defaultPrevented ||
      shouldIgnoreCaptureState
    ) {
      return;
    }
    const wasBlockedOnCapture = shouldIgnoreCaptureState;
    queueMicrotask(function() {
      if (event.defaultPrevented || wasBlockedOnCapture) {
        return;
      }
      if (window.parent && window.parent !== window) {
        window.parent.postMessage({'type': 'escapeKey'}, '*');
      }
    });
  });
})();</script><script data-bard-client-injected="true">(function() {
  function normalizeSlug(str) {
    try {
      return str
        .trim()
        .toLowerCase()
        .replace(/[^p{L}p{N}s_-]/gu, '')
        .replace(/s+/g, '-');
    } catch (e) {
      return str
        .trim()
        .toLowerCase()
        .replace(/[^a-z0-9s_-]/g, '')
        .replace(/s+/g, '-');
    }
  }

  function findTargetElement(hash) {
    if (!hash || hash === '#') {
      return null;
    }
    const rawId = hash.startsWith('#') ? hash.slice(1) : hash;
    let decodedId = rawId;
    try {
      decodedId = decodeURIComponent(rawId);
    } catch (e) {
      // Ignore URI malformed errors.
    }

    // 1. Direct ID match (raw and decoded).
    let target = document.getElementById(rawId) || document.getElementById(decodedId);
    if (target) {
      return target;
    }

    // 2. Name attribute match (<a name="...">).
    try {
      if (typeof CSS !== 'undefined' && CSS.escape) {
        target =
          document.querySelector('[name="' + CSS.escape(rawId) + '"]') ||
          document.querySelector('[name="' + CSS.escape(decodedId) + '"]');
      } else {
        const namedElements = document.getElementsByName(rawId);
        if (namedElements && namedElements.length > 0) {
          return namedElements[0];
        }
      }
    } catch (e) {
      // Ignore querySelector syntax errors.
    }
    if (target) {
      return target;
    }

    // 3. Match heading text by slug (for Markdown TOCs where headings lack explicit IDs).
    const targetSlug = normalizeSlug(decodedId);
    if (targetSlug) {
      for (const heading of document.querySelectorAll('h1, h2, h3, h4, h5, h6')) {
        if (normalizeSlug(heading.textContent || '') === targetSlug) {
          return heading;
        }
      }
    }

    return null;
  }

  document.addEventListener('click', function(event) {
    const target = event.target;
    const anchor = target && typeof target.closest === 'function' ? target.closest('a') : null;
    if (!anchor) {
      return;
    }

    const href = anchor.getAttribute('href');
    if (
      !href ||
      href.trim().toLowerCase().startsWith('javascript:') ||
      anchor.hasAttribute('download')
    ) {
      return;
    }

    // Check if the link is an in-page hash / anchor link.
    if (href.startsWith('#')) {
      event.preventDefault();
      const targetElement = findTargetElement(href);
      if (targetElement) {
        targetElement.scrollIntoView({behavior: 'smooth', block: 'start'});
      }
      return;
    }

    // Check if the URL has the same origin/pathname but with a hash.
    try {
      const url = new URL(anchor.href, window.location.href);
      if (
        url.hash &&
        url.origin === window.location.origin &&
        url.pathname === window.location.pathname
      ) {
        event.preventDefault();
        const targetElement = findTargetElement(url.hash);
        if (targetElement) {
          targetElement.scrollIntoView({behavior: 'smooth', block: 'start'});
        }
        return;
      }
    } catch (e) {
      // Fall through if URL parsing fails.
    }

    // For all external or full navigation links, prevent iframe-level navigation
    // (which breaks in AGSA WebView or sandboxed iframes) and ensure they open
    // safely in a new tab/window.
    if (anchor.target !== '_blank') {
      event.preventDefault();
      window.open(anchor.href, '_blank', 'noopener,noreferrer');
    }
  }, {capture: true});
})();</script><script data-bard-client-injected="true">(function(){'use strict';function a(){window.parent.postMessage({type:"interaction"},"*")}window.addEventListener("click",a,{capture:!0,passive:!0});window.addEventListener("touchstart",a,{capture:!0,passive:!0});window.addEventListener("keydown",a,{capture:!0,passive:!0});}).call(this);
</script><script data-bard-client-injected="true">(function() {
  const originalConsoleLog = console.log;
  const originalConsoleError = console.error;

    /**
   * Normalizes an error event or a promise rejection reason into a structured error object.
   * @param {*} errorEventOrReason The error object or reason.
   * @return {object} Structured error data { message, name, stack }.
   */
  function getErrorObject(errorEventOrReason) {
    if (errorEventOrReason instanceof Error) {
      return {
        message: errorEventOrReason.message,
        name: errorEventOrReason.name,
        stack: errorEventOrReason.stack,
      };
    }
    // Fallback for non-Error objects.
    try {
      return {
        message: JSON.stringify(errorEventOrReason),
        name: 'UnknownErrorType',
        stack: null,
      };
    } catch (e) {
      return {
        message: String(errorEventOrReason),
        name: 'UnknownErrorTypeNonStringifiable',
        stack: null,
      };
    }
  }

  /**
   * Converts an array of arguments (from log/error) into a single string.
   * Handles Error objects specially to include their message and stack.
   * @param {Array<*>} args - Arguments passed to console methods.
   * @return {string} A string representation of the arguments.
   */
  function stringifyArgs(args) {
    return args
      .map((arg) => {
        if (arg instanceof Error) {
          const {message, stack} = arg;
          return `Error: ${message}${stack ? ('\nStack: ' + stack) : ''}`;
        }
        if (typeof arg === 'object' && arg !== null) {
          try {
            return JSON.stringify(arg);
          } catch (error) {
            return '[Circular Object]';
          }
        } else {
          return String(arg);
        }
      })
      .join(' ');
  }

  console.log = function(...args) {
    const logString = stringifyArgs(args);
    window.parent.postMessage({ type: 'log', message: logString }, '*');
    originalConsoleLog.apply(console, args);
  };

  console.error = function(...args) {
    let errorData;
    if (args.length > 0 && args[0] instanceof Error) {
      const err = args[0];
      // If the first arg is an Error, capture its details.
      errorData = {
        type: 'error',
        source: 'CONSOLE_ERROR',
        ...getErrorObject(err),
        rawArgsString: stringifyArgs(args.slice(1)),
        timestamp: new Date().toISOString(),
      };
    } else {
      // If not an Error object, treat all args as a general error message.
      errorData = {
        type: 'error',
        source: 'CONSOLE_ERROR',
        message: stringifyArgs(args),
        name: 'ConsoleLoggedError',
        stack: null,
        timestamp: new Date().toISOString(),
      };
    }
    window.parent.postMessage(errorData, '*');
    originalConsoleError.apply(console, args);
  };

  // Listen for global unhandled synchronous errors.
  window.addEventListener('error', function(event) {
    const errorDetails = event.error ? getErrorObject(event.error) : {
      message: event.message,
      name: 'GlobalError',
      stack: null,
      filename: event.filename,
      lineno: event.lineno,
      colno: event.colno,
    };

    window.parent.postMessage({
      type: 'error',
      source: 'global',
      ...errorDetails,
      message: errorDetails.message || event.message,
      timestamp: new Date().toISOString(),
    }, '*');
  });

  // Listen for unhandled promise rejections (asynchronous errors).
  window.addEventListener('unhandledrejection', function(event) {
    const errorDetails = getErrorObject(event.reason);

    window.parent.postMessage({
      type: 'error',
      source: 'unhandledrejection',
      ...errorDetails,
      message: errorDetails.message || 'Unhandled Promise Rejection',
      timestamp: new Date().toISOString(),
    }, '*');
  });

})();</script>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <!-- Play Store / PWA Metadata -->
    <meta name="theme-color" content="#0b0e0d">
    <meta name="description" content="Bunker Mode — A calm, distraction-free daily mindfulness schedule, 15/30-minute singing bowl bell, breathwork pacer, slow sipping tracker, and intermittent fasting companion.">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Bunker Mode">
    <link rel="manifest" href="./manifest.json">
    <title>Bunker Mode — Daily Practice &amp; Schedule</title>

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Tone.js for synthesized singing bowl & breath chimes (no external audio URLs) -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js" crossorigin="anonymous"></script>
    <!-- Inter Font -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&amp;display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                    },
                    colors: {
                        obsidian: '#0b0e0d',
                        surface: '#141917',
                        surfaceLight: '#1c2421',
                        borderZen: '#26312d',
                        sage: {
                            300: '#a7f3d0',
                            400: '#6ee7b7',
                            500: '#10b981',
                            600: '#059669',
                            900: '#064e3b',
                        },
                        amberZen: {
                            300: '#fcd34d',
                            400: '#fbbf24',
                            500: '#f59e0b',
                            900: '#78350f',
                        }
                    }
                }
            }
        };
    </script>

    <style>
        /* Base Zen Obsidian Theme */
        html, body {
            background-color: #0b0e0d;
            color: #eef2f0;
            font-family: 'Inter', system-ui, sans-serif;
            -webkit-tap-highlight-color: transparent;
            overscroll-behavior-y: none;
        }

        /* Subtle dark scrollbar */
        ::-webkit-scrollbar {
            width: 5px;
            height: 5px;
        }
        ::-webkit-scrollbar-track {
            background: #0b0e0d;
        }
        ::-webkit-scrollbar-thumb {
            background: #26312d;
            border-radius: 9999px;
        }

        /* Breathing orb smooth scale & color transitions */
        #breath-orb, #bell-breath-orb {
            transition-property: transform, background-color, box-shadow, border-color;
            transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
        }

        /* Singing bowl ripple animation */
        @keyframes zenRipple {
            0% { transform: scale(0.92); opacity: 0.75; }
            100% { transform: scale(1.7); opacity: 0; }
        }
        .bell-ripple {
            animation: zenRipple 2.2s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }

        /* Safe bottom spacing above fixed navigation */
        .pb-nav {
            padding-bottom: 5.75rem;
        }
    </style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:Inter, system-ui, sans-serif;font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.pointer-events-none{pointer-events:none}.fixed{position:fixed}.absolute{position:absolute}.relative{position:relative}.sticky{position:sticky}.inset-0{inset:0px}.inset-x-0{left:0px;right:0px}.bottom-0{bottom:0px}.top-0{top:0px}.left-1\/2{left:50%}.top-20{top:5rem}.z-40{z-index:40}.z-50{z-index:50}.col-span-2{grid-column:span 2 / span 2}.mx-auto{margin-left:auto;margin-right:auto}.mb-0\.5{margin-bottom:0.125rem}.mb-2\.5{margin-bottom:0.625rem}.mr-1{margin-right:0.25rem}.mt-0\.5{margin-top:0.125rem}.mt-1{margin-top:0.25rem}.mt-1\.5{margin-top:0.375rem}.mt-2{margin-top:0.5rem}.mt-2\.5{margin-top:0.625rem}.mt-3{margin-top:0.75rem}.mt-4{margin-top:1rem}.block{display:block}.inline-block{display:inline-block}.flex{display:flex}.inline-flex{display:inline-flex}.grid{display:grid}.hidden{display:none}.h-12{height:3rem}.h-2{height:0.5rem}.h-2\.5{height:0.625rem}.h-20{height:5rem}.h-28{height:7rem}.h-3{height:0.75rem}.h-36{height:9rem}.h-4{height:1rem}.h-5{height:1.25rem}.h-52{height:13rem}.h-6{height:1.5rem}.h-full{height:100%}.h-3\.5{height:0.875rem}.max-h-\[90vh\]{max-height:90vh}.min-h-screen{min-height:100vh}.w-11{width:2.75rem}.w-12{width:3rem}.w-2\.5{width:0.625rem}.w-20{width:5rem}.w-28{width:7rem}.w-36{width:9rem}.w-4{width:1rem}.w-5{width:1.25rem}.w-52{width:13rem}.w-full{width:100%}.w-3\.5{width:0.875rem}.w-6{width:1.5rem}.min-w-0{min-width:0px}.max-w-full{max-width:100%}.max-w-sm{max-width:24rem}.max-w-xl{max-width:36rem}.max-w-xs{max-width:20rem}.flex-1{flex:1 1 0%}.shrink-0{flex-shrink:0}.translate-x-0{--tw-translate-x:0px;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.-translate-x-1\/2{--tw-translate-x:-50%;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.-rotate-90{--tw-rotate:-90deg;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.transform{transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.cursor-pointer{cursor:pointer}.grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.grid-cols-4{grid-template-columns:repeat(4, minmax(0, 1fr))}.flex-col{flex-direction:column}.items-start{align-items:flex-start}.items-end{align-items:flex-end}.items-center{align-items:center}.items-baseline{align-items:baseline}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.gap-1{gap:0.25rem}.gap-1\.5{gap:0.375rem}.gap-2{gap:0.5rem}.gap-2\.5{gap:0.625rem}.gap-3{gap:0.75rem}.space-y-1 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.25rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.25rem * var(--tw-space-y-reverse))}.space-y-1\.5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.375rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.375rem * var(--tw-space-y-reverse))}.space-y-2 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.5rem * var(--tw-space-y-reverse))}.space-y-2\.5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.625rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.625rem * var(--tw-space-y-reverse))}.space-y-3 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.75rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.75rem * var(--tw-space-y-reverse))}.space-y-4 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1rem * var(--tw-space-y-reverse))}.space-y-5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.25rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.25rem * var(--tw-space-y-reverse))}.space-y-6 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.5rem * var(--tw-space-y-reverse))}.overflow-hidden{overflow:hidden}.overflow-y-auto{overflow-y:auto}.overflow-x-hidden{overflow-x:hidden}.truncate{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.whitespace-nowrap{white-space:nowrap}.rounded-2xl{border-radius:1rem}.rounded-3xl{border-radius:1.5rem}.rounded-full{border-radius:9999px}.rounded-lg{border-radius:0.5rem}.rounded-xl{border-radius:0.75rem}.rounded-md{border-radius:0.375rem}.border{border-width:1px}.border-2{border-width:2px}.border-b{border-bottom-width:1px}.border-t{border-top-width:1px}.border-amberZen-300{--tw-border-opacity:1;border-color:rgb(252 211 77 / var(--tw-border-opacity, 1))}.border-amberZen-400\/30{border-color:rgb(251 191 36 / 0.3)}.border-amberZen-400\/40{border-color:rgb(251 191 36 / 0.4)}.border-amberZen-400\/50{border-color:rgb(251 191 36 / 0.5)}.border-amberZen-400\/70{border-color:rgb(251 191 36 / 0.7)}.border-borderZen{--tw-border-opacity:1;border-color:rgb(38 49 45 / var(--tw-border-opacity, 1))}.border-borderZen\/60{border-color:rgb(38 49 45 / 0.6)}.border-borderZen\/70{border-color:rgb(38 49 45 / 0.7)}.border-purple-400\/40{border-color:rgb(192 132 252 / 0.4)}.border-sage-400\/30{border-color:rgb(110 231 183 / 0.3)}.border-sage-400\/40{border-color:rgb(110 231 183 / 0.4)}.border-sage-400\/50{border-color:rgb(110 231 183 / 0.5)}.border-sage-400\/60{border-color:rgb(110 231 183 / 0.6)}.border-sage-400\/70{border-color:rgb(110 231 183 / 0.7)}.border-sage-500\/35{border-color:rgb(16 185 129 / 0.35)}.border-sky-400\/40{border-color:rgb(56 189 248 / 0.4)}.border-sky-400\/50{border-color:rgb(56 189 248 / 0.5)}.border-transparent{border-color:transparent}.border-sky-400\/35{border-color:rgb(56 189 248 / 0.35)}.border-sage-400{--tw-border-opacity:1;border-color:rgb(110 231 183 / var(--tw-border-opacity, 1))}.bg-amberZen-400{--tw-bg-opacity:1;background-color:rgb(251 191 36 / var(--tw-bg-opacity, 1))}.bg-amberZen-500{--tw-bg-opacity:1;background-color:rgb(245 158 11 / var(--tw-bg-opacity, 1))}.bg-amberZen-500\/15{background-color:rgb(245 158 11 / 0.15)}.bg-amberZen-500\/20{background-color:rgb(245 158 11 / 0.2)}.bg-black\/80{background-color:rgb(0 0 0 / 0.8)}.bg-black\/85{background-color:rgb(0 0 0 / 0.85)}.bg-gray-400{--tw-bg-opacity:1;background-color:rgb(156 163 175 / var(--tw-bg-opacity, 1))}.bg-obsidian{--tw-bg-opacity:1;background-color:rgb(11 14 13 / var(--tw-bg-opacity, 1))}.bg-obsidian\/50{background-color:rgb(11 14 13 / 0.5)}.bg-obsidian\/60{background-color:rgb(11 14 13 / 0.6)}.bg-obsidian\/70{background-color:rgb(11 14 13 / 0.7)}.bg-obsidian\/95{background-color:rgb(11 14 13 / 0.95)}.bg-purple-500\/20{background-color:rgb(168 85 247 / 0.2)}.bg-purple-500\/25{background-color:rgb(168 85 247 / 0.25)}.bg-sage-400{--tw-bg-opacity:1;background-color:rgb(110 231 183 / var(--tw-bg-opacity, 1))}.bg-sage-500{--tw-bg-opacity:1;background-color:rgb(16 185 129 / var(--tw-bg-opacity, 1))}.bg-sage-500\/10{background-color:rgb(16 185 129 / 0.1)}.bg-sage-500\/15{background-color:rgb(16 185 129 / 0.15)}.bg-sage-500\/20{background-color:rgb(16 185 129 / 0.2)}.bg-sage-500\/25{background-color:rgb(16 185 129 / 0.25)}.bg-sage-900\/25{background-color:rgb(6 78 59 / 0.25)}.bg-sky-500\/15{background-color:rgb(14 165 233 / 0.15)}.bg-sky-500\/20{background-color:rgb(14 165 233 / 0.2)}.bg-surface{--tw-bg-opacity:1;background-color:rgb(20 25 23 / var(--tw-bg-opacity, 1))}.bg-surfaceLight{--tw-bg-opacity:1;background-color:rgb(28 36 33 / var(--tw-bg-opacity, 1))}.bg-surfaceLight\/60{background-color:rgb(28 36 33 / 0.6)}.bg-sky-500{--tw-bg-opacity:1;background-color:rgb(14 165 233 / var(--tw-bg-opacity, 1))}.bg-obsidian\/80{background-color:rgb(11 14 13 / 0.8)}.bg-surface\/60{background-color:rgb(20 25 23 / 0.6)}.bg-gradient-to-br{background-image:linear-gradient(to bottom right, var(--tw-gradient-stops))}.bg-gradient-to-r{background-image:linear-gradient(to right, var(--tw-gradient-stops))}.from-amberZen-500{--tw-gradient-from:#f59e0b var(--tw-gradient-from-position);--tw-gradient-to:rgb(245 158 11 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-purple-600{--tw-gradient-from:#9333ea var(--tw-gradient-from-position);--tw-gradient-to:rgb(147 51 234 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-sage-600{--tw-gradient-from:#059669 var(--tw-gradient-from-position);--tw-gradient-to:rgb(5 150 105 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-sage-900\/50{--tw-gradient-from:rgb(6 78 59 / 0.5) var(--tw-gradient-from-position);--tw-gradient-to:rgb(6 78 59 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-sky-600{--tw-gradient-from:#0284c7 var(--tw-gradient-from-position);--tw-gradient-to:rgb(2 132 199 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-surfaceLight{--tw-gradient-from:#1c2421 var(--tw-gradient-from-position);--tw-gradient-to:rgb(28 36 33 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.via-surface{--tw-gradient-to:rgb(20 25 23 / 0)  var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), #141917 var(--tw-gradient-via-position), var(--tw-gradient-to)}.via-surfaceLight{--tw-gradient-to:rgb(28 36 33 / 0)  var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), #1c2421 var(--tw-gradient-via-position), var(--tw-gradient-to)}.to-amberZen-300{--tw-gradient-to:#fcd34d var(--tw-gradient-to-position)}.to-obsidian{--tw-gradient-to:#0b0e0d var(--tw-gradient-to-position)}.to-purple-400{--tw-gradient-to:#c084fc var(--tw-gradient-to-position)}.to-sage-400{--tw-gradient-to:#6ee7b7 var(--tw-gradient-to-position)}.to-sky-400{--tw-gradient-to:#38bdf8 var(--tw-gradient-to-position)}.to-surface{--tw-gradient-to:#141917 var(--tw-gradient-to-position)}.p-1{padding:0.25rem}.p-1\.5{padding:0.375rem}.p-2{padding:0.5rem}.p-2\.5{padding:0.625rem}.p-3{padding:0.75rem}.p-3\.5{padding:0.875rem}.p-4{padding:1rem}.p-5{padding:1.25rem}.p-6{padding:1.5rem}.px-1\.5{padding-left:0.375rem;padding-right:0.375rem}.px-2{padding-left:0.5rem;padding-right:0.5rem}.px-2\.5{padding-left:0.625rem;padding-right:0.625rem}.px-3{padding-left:0.75rem;padding-right:0.75rem}.px-3\.5{padding-left:0.875rem;padding-right:0.875rem}.px-4{padding-left:1rem;padding-right:1rem}.py-0\.5{padding-top:0.125rem;padding-bottom:0.125rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-1\.5{padding-top:0.375rem;padding-bottom:0.375rem}.py-2{padding-top:0.5rem;padding-bottom:0.5rem}.py-2\.5{padding-top:0.625rem;padding-bottom:0.625rem}.py-3{padding-top:0.75rem;padding-bottom:0.75rem}.py-3\.5{padding-top:0.875rem;padding-bottom:0.875rem}.py-4{padding-top:1rem;padding-bottom:1rem}.py-8{padding-top:2rem;padding-bottom:2rem}.px-0\.5{padding-left:0.125rem;padding-right:0.125rem}.px-1{padding-left:0.25rem;padding-right:0.25rem}.pb-4{padding-bottom:1rem}.pt-1{padding-top:0.25rem}.pt-2{padding-top:0.5rem}.pt-4{padding-top:1rem}.pb-3\.5{padding-bottom:0.875rem}.text-left{text-align:left}.text-center{text-align:center}.text-right{text-align:right}.text-2xl{font-size:1.5rem;line-height:2rem}.text-3xl{font-size:1.875rem;line-height:2.25rem}.text-4xl{font-size:2.25rem;line-height:2.5rem}.text-5xl{font-size:3rem;line-height:1}.text-\[10px\]{font-size:10px}.text-\[11px\]{font-size:11px}.text-base{font-size:1rem;line-height:1.5rem}.text-lg{font-size:1.125rem;line-height:1.75rem}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xl{font-size:1.25rem;line-height:1.75rem}.text-xs{font-size:0.75rem;line-height:1rem}.font-bold{font-weight:700}.font-light{font-weight:300}.font-medium{font-weight:500}.font-normal{font-weight:400}.font-semibold{font-weight:600}.uppercase{text-transform:uppercase}.tabular-nums{--tw-numeric-spacing:tabular-nums;font-variant-numeric:var(--tw-ordinal) var(--tw-slashed-zero) var(--tw-numeric-figure) var(--tw-numeric-spacing) var(--tw-numeric-fraction)}.leading-relaxed{line-height:1.625}.leading-tight{line-height:1.25}.leading-snug{line-height:1.375}.tracking-tight{letter-spacing:-0.025em}.tracking-wider{letter-spacing:0.05em}.tracking-widest{letter-spacing:0.1em}.text-amberZen-300{--tw-text-opacity:1;color:rgb(252 211 77 / var(--tw-text-opacity, 1))}.text-amberZen-300\/80{color:rgb(252 211 77 / 0.8)}.text-amberZen-400{--tw-text-opacity:1;color:rgb(251 191 36 / var(--tw-text-opacity, 1))}.text-gray-100{--tw-text-opacity:1;color:rgb(243 244 246 / var(--tw-text-opacity, 1))}.text-gray-200{--tw-text-opacity:1;color:rgb(229 231 235 / var(--tw-text-opacity, 1))}.text-gray-300{--tw-text-opacity:1;color:rgb(209 213 219 / var(--tw-text-opacity, 1))}.text-gray-400{--tw-text-opacity:1;color:rgb(156 163 175 / var(--tw-text-opacity, 1))}.text-gray-500{--tw-text-opacity:1;color:rgb(107 114 128 / var(--tw-text-opacity, 1))}.text-obsidian{--tw-text-opacity:1;color:rgb(11 14 13 / var(--tw-text-opacity, 1))}.text-purple-200{--tw-text-opacity:1;color:rgb(233 213 255 / var(--tw-text-opacity, 1))}.text-purple-300{--tw-text-opacity:1;color:rgb(216 180 254 / var(--tw-text-opacity, 1))}.text-purple-400{--tw-text-opacity:1;color:rgb(192 132 252 / var(--tw-text-opacity, 1))}.text-red-400{--tw-text-opacity:1;color:rgb(248 113 113 / var(--tw-text-opacity, 1))}.text-sage-300{--tw-text-opacity:1;color:rgb(167 243 208 / var(--tw-text-opacity, 1))}.text-sage-400{--tw-text-opacity:1;color:rgb(110 231 183 / var(--tw-text-opacity, 1))}.text-sky-200{--tw-text-opacity:1;color:rgb(186 230 253 / var(--tw-text-opacity, 1))}.text-sky-300{--tw-text-opacity:1;color:rgb(125 211 252 / var(--tw-text-opacity, 1))}.text-sky-400{--tw-text-opacity:1;color:rgb(56 189 248 / var(--tw-text-opacity, 1))}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.underline{-webkit-text-decoration-line:underline;text-decoration-line:underline}.line-through{-webkit-text-decoration-line:line-through;text-decoration-line:line-through}.underline-offset-2{text-underline-offset:2px}.opacity-80{opacity:0.8}.opacity-0{opacity:0}.shadow{--tw-shadow:0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 1px 3px 0 var(--tw-shadow-color), 0 1px 2px -1px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-2xl{--tw-shadow:0 25px 50px -12px rgb(0 0 0 / 0.25);--tw-shadow-colored:0 25px 50px -12px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-\[0_0_12px_rgba\(251\2c 191\2c 36\2c 0\.7\)\]{--tw-shadow:0 0 12px rgba(251,191,36,0.7);--tw-shadow-colored:0 0 12px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-\[0_0_24px_rgba\(251\2c 191\2c 36\2c 0\.2\)\]{--tw-shadow:0 0 24px rgba(251,191,36,0.2);--tw-shadow-colored:0 0 24px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-\[0_0_30px_rgba\(16\2c 185\2c 129\2c 0\.2\)\]{--tw-shadow:0 0 30px rgba(16,185,129,0.2);--tw-shadow-colored:0 0 30px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-\[0_0_8px_rgba\(110\2c 231\2c 183\2c 0\.65\)\]{--tw-shadow:0 0 8px rgba(110,231,183,0.65);--tw-shadow-colored:0 0 8px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-xl{--tw-shadow:0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 20px 25px -5px var(--tw-shadow-color), 0 8px 10px -6px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.backdrop-blur-md{--tw-backdrop-blur:blur(12px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.backdrop-blur-sm{--tw-backdrop-blur:blur(4px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.transition{transition-property:color, background-color, border-color, fill, stroke, opacity, box-shadow, transform, filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-all{transition-property:all;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-colors{transition-property:color, background-color, border-color, fill, stroke, -webkit-text-decoration-color;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, -webkit-text-decoration-color;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-transform{transition-property:transform;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.duration-200{transition-duration:200ms}.duration-300{transition-duration:300ms}.duration-500{transition-duration:500ms}.selection\:bg-sage-500\/30 *::selection{background-color:rgb(16 185 129 / 0.3)}.selection\:text-sage-300 *::selection{--tw-text-opacity:1;color:rgb(167 243 208 / var(--tw-text-opacity, 1))}.selection\:bg-sage-500\/30::selection{background-color:rgb(16 185 129 / 0.3)}.selection\:text-sage-300::selection{--tw-text-opacity:1;color:rgb(167 243 208 / var(--tw-text-opacity, 1))}.hover\:border-amberZen-400\/50:hover{border-color:rgb(251 191 36 / 0.5)}.hover\:border-amberZen-400\/60:hover{border-color:rgb(251 191 36 / 0.6)}.hover\:border-borderZen:hover{--tw-border-opacity:1;border-color:rgb(38 49 45 / var(--tw-border-opacity, 1))}.hover\:border-purple-400\/50:hover{border-color:rgb(192 132 252 / 0.5)}.hover\:border-sage-400\/50:hover{border-color:rgb(110 231 183 / 0.5)}.hover\:border-sky-400\/50:hover{border-color:rgb(56 189 248 / 0.5)}.hover\:border-borderZen\/90:hover{border-color:rgb(38 49 45 / 0.9)}.hover\:bg-amberZen-400:hover{--tw-bg-opacity:1;background-color:rgb(251 191 36 / var(--tw-bg-opacity, 1))}.hover\:bg-amberZen-500\/25:hover{background-color:rgb(245 158 11 / 0.25)}.hover\:bg-borderZen:hover{--tw-bg-opacity:1;background-color:rgb(38 49 45 / var(--tw-bg-opacity, 1))}.hover\:bg-purple-500\/30:hover{background-color:rgb(168 85 247 / 0.3)}.hover\:bg-sage-400:hover{--tw-bg-opacity:1;background-color:rgb(110 231 183 / var(--tw-bg-opacity, 1))}.hover\:bg-sage-500\/25:hover{background-color:rgb(16 185 129 / 0.25)}.hover\:bg-sky-500\/25:hover{background-color:rgb(14 165 233 / 0.25)}.hover\:bg-sky-500\/30:hover{background-color:rgb(14 165 233 / 0.3)}.hover\:bg-surfaceLight:hover{--tw-bg-opacity:1;background-color:rgb(28 36 33 / var(--tw-bg-opacity, 1))}.hover\:bg-surfaceLight\/50:hover{background-color:rgb(28 36 33 / 0.5)}.hover\:bg-sky-400:hover{--tw-bg-opacity:1;background-color:rgb(56 189 248 / var(--tw-bg-opacity, 1))}.hover\:bg-surfaceLight\/40:hover{background-color:rgb(28 36 33 / 0.4)}.hover\:bg-obsidian:hover{--tw-bg-opacity:1;background-color:rgb(11 14 13 / var(--tw-bg-opacity, 1))}.hover\:text-gray-200:hover{--tw-text-opacity:1;color:rgb(229 231 235 / var(--tw-text-opacity, 1))}.hover\:text-gray-300:hover{--tw-text-opacity:1;color:rgb(209 213 219 / var(--tw-text-opacity, 1))}.hover\:text-white:hover{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.hover\:text-sage-300:hover{--tw-text-opacity:1;color:rgb(167 243 208 / var(--tw-text-opacity, 1))}.focus\:border-sage-400:focus{--tw-border-opacity:1;border-color:rgb(110 231 183 / var(--tw-border-opacity, 1))}.focus\:outline-none:focus{outline:2px solid transparent;outline-offset:2px}.active\:scale-95:active{--tw-scale-x:.95;--tw-scale-y:.95;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}@media (min-width: 640px){.sm\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.sm\:grid-cols-4{grid-template-columns:repeat(4, minmax(0, 1fr))}.sm\:text-lg{font-size:1.125rem;line-height:1.75rem}}</style><link rel="icon" href="data:image/svg+xml;charset=utf-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%20512%20512%22%3E%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%3Crect%20width%3D%22512%22%20height%3D%22512%22%20rx%3D%22112%22%20fill%3D%22%230b0e0d%22%2F%3E%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%3Ccircle%20cx%3D%22256%22%20cy%3D%22256%22%20r%3D%22168%22%20fill%3D%22none%22%20stroke%3D%22%2310b981%22%20stroke-width%3D%2224%22%2F%3E%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%3Ccircle%20cx%3D%22256%22%20cy%3D%22256%22%20r%3D%2272%22%20fill%3D%22%23fbbf24%22%20opacity%3D%220.9%22%2F%3E%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%3C%2Fsvg%3E"><link rel="apple-touch-icon" href="data:image/svg+xml;charset=utf-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%20512%20512%22%3E%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%3Crect%20width%3D%22512%22%20height%3D%22512%22%20rx%3D%22112%22%20fill%3D%22%230b0e0d%22%2F%3E%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%3Ccircle%20cx%3D%22256%22%20cy%3D%22256%22%20r%3D%22168%22%20fill%3D%22none%22%20stroke%3D%22%2310b981%22%20stroke-width%3D%2224%22%2F%3E%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%3Ccircle%20cx%3D%22256%22%20cy%3D%22256%22%20r%3D%2272%22%20fill%3D%22%23fbbf24%22%20opacity%3D%220.9%22%2F%3E%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%3C%2Fsvg%3E"></head>
<body class="min-h-screen overflow-x-hidden selection:bg-sage-500/30 selection:text-sage-300">

    <!-- ==================== STICKY TOP HEADER ==================== -->
    <header class="sticky top-0 z-40 bg-obsidian/95 backdrop-blur-md border-b border-borderZen">
        <div class="max-w-xl mx-auto px-4 py-3">
            <div class="flex items-center justify-between gap-2">
                <!-- App Brand & Date -->
                <div class="min-w-0">
                    <div class="flex items-center gap-2">
                        <span class="inline-block w-2.5 h-2.5 rounded-full bg-sage-400 shadow-[0_0_8px_rgba(110,231,183,0.65)]"></span>
                        <h1 class="text-base sm:text-lg font-semibold tracking-tight text-white truncate">Bunker Mode</h1>
                    </div>
                    <p id="header-date" class="text-xs text-gray-400 mt-0.5 truncate">Monday, Dec 21</p>
                </div>

                <!-- Right Controls: Live Bell Pill + Sound + Settings -->
                <div class="flex items-center gap-2 shrink-0">
                    <!-- Mindfulness Bell Quick Toggle Pill -->
                    <button id="header-bell-pill" onclick="toggleMindfulnessBell()" class="flex items-center gap-1.5 px-3 py-2 rounded-xl border hover:border-amberZen-400/60 transition-all active:scale-95 text-xs font-medium border-amberZen-400/70 bg-amberZen-500/15" title="Start or Pause Mindfulness Bell">
                        <svg class="w-4 h-4 text-amberZen-400" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9"></path>
                        </svg>
                        <span id="header-bell-time" class="tabular-nums text-gray-200">03:39</span>
                    </button>

                    <!-- Sound Mute/Unmute -->
                    <button id="sound-toggle-btn" onclick="toggleSound()" class="p-2 rounded-xl bg-surfaceLight border border-borderZen text-gray-300 hover:text-white active:scale-95 transition-all" aria-label="Toggle Sound" title="Sound On/Off">
                        <svg id="sound-on-icon" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z"></path>
                        </svg>
                        <svg id="sound-off-icon" class="w-4 h-4 hidden text-red-400" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z"></path>
                            <path stroke-linecap="round" stroke-linejoin="round" d="M17 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2"></path>
                        </svg>
                    </button>

                    <!-- Settings & Privacy Button -->
                    <button onclick="openSettingsModal()" class="p-2 rounded-xl bg-surfaceLight border border-borderZen text-gray-300 hover:text-white active:scale-95 transition-all" aria-label="Settings and Privacy" title="Settings &amp; Privacy">
                        <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"></path>
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
                        </svg>
                    </button>
                </div>
            </div>

            <!-- Daily Completion Progress Bar -->
            <div class="mt-3 flex items-center gap-3">
                <div class="flex-1 h-2 bg-surfaceLight rounded-full overflow-hidden border border-borderZen/70">
                    <div id="daily-progress-bar" class="h-full bg-gradient-to-r from-sage-600 to-sage-400 rounded-full transition-all duration-300" style="width: 84%;"></div>
                </div>
                <span id="daily-progress-text" class="text-[11px] font-medium text-sage-300 tabular-nums shrink-0">84% Locked In</span>
            </div>
        </div>
    </header>

    <!-- ==================== MAIN CONTENT CONTAINER ==================== -->
    <main class="max-w-xl mx-auto px-4 pt-4 pb-nav space-y-5">

        <!-- Smart Chrome Install Banner (Auto-hides once installed or in Play Store app) -->
        <div id="chrome-install-banner" class="hidden rounded-2xl bg-gradient-to-r from-sage-900/50 via-surfaceLight to-surface border border-sage-400/40 p-3.5">
            <div class="flex items-start justify-between gap-3">
                <div class="space-y-1 min-w-0">
                    <span id="chrome-install-title" class="text-xs font-semibold text-sage-300 block">Install Bunker Mode on Phone</span>
                    <p id="chrome-install-desc" class="text-[11px] text-gray-300 leading-relaxed">Add Bunker Mode to your home screen for full-screen app mode.</p>
                </div>
                <button onclick="dismissInstallBanner()" class="p-1 rounded-lg text-gray-400 hover:text-white shrink-0" aria-label="Dismiss">
                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"></path>
                    </svg>
                </button>
            </div>
            <div class="mt-2.5 flex items-center gap-2">
                <button id="chrome-install-action-btn" onclick="handleBannerInstallClick()" class="flex-1 py-2 px-3 rounded-xl bg-sage-500 hover:bg-sage-400 text-obsidian text-xs font-semibold transition-all active:scale-95">
                    Install to Home Screen
                </button>
            </div>
        </div>

        <!-- ================================================================ -->
        <!-- TAB 1: DAILY SCHEDULE                                            -->
        <!-- ================================================================ -->
        <section id="tab-schedule" class="space-y-5 hidden">

            <!-- Personal Gatha Anchor Card -->
            <div class="rounded-2xl bg-gradient-to-br from-surfaceLight via-surface to-obsidian border border-borderZen p-4 relative overflow-hidden">
                <div class="flex items-start justify-between gap-3">
                    <div class="space-y-1 min-w-0">
                        <div class="flex items-center gap-2">
                            <span class="text-[10px] font-semibold uppercase tracking-widest text-amberZen-400">Personal Gatha Anchor</span>
                            <button onclick="openSettingsModal()" class="text-[10px] text-gray-500 hover:text-gray-300 underline underline-offset-2">Edit</button>
                        </div>
                        <p id="gatha-display-text" class="text-sm text-gray-100 leading-relaxed font-normal">"Easy, it's just wind. It's all a matter of opinion. Maybe it does matter, maybe it doesn't matter, but who cares."</p>
                    </div>
                    <button onclick="inviteBell(true)" class="shrink-0 p-2.5 rounded-xl bg-amberZen-500/15 border border-amberZen-400/30 text-amberZen-300 hover:bg-amberZen-500/25 active:scale-95 transition-all" title="Invite Bell &amp; 3 Slow Breaths">
                        <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9"></path>
                        </svg>
                    </button>
                </div>
            </div>

            <!-- Live At-a-Glance Summary Card -->
            <div class="rounded-2xl bg-surface border border-borderZen p-4 space-y-3">
                <div class="flex items-center justify-between gap-3">
                    <div class="min-w-0">
                        <span class="text-[10px] font-semibold uppercase tracking-widest text-sage-400">Next Up</span>
                        <p id="glance-next-title" class="text-sm font-semibold text-white truncate mt-0.5">Evening Wind-Down Breathing (5–10 Min)</p>
                        <p id="glance-next-section" class="text-[11px] text-gray-400 truncate">Evening • Tap Mark Done when finished</p>
                    </div>
                    <button id="glance-next-check-btn" onclick="completeNextTask()" class="shrink-0 px-3 py-2 rounded-xl bg-sage-500/15 border border-sage-400/40 text-sage-300 hover:bg-sage-500/25 text-xs font-semibold transition-all active:scale-95">
                        Mark Done
                    </button>
                </div>
                <div class="grid grid-cols-3 gap-2 pt-2 border-t border-borderZen/70">
                    <button onclick="switchTab('rituals')" class="p-2.5 rounded-xl bg-obsidian/70 border border-borderZen/60 text-left hover:border-sky-400/50 transition-all active:scale-95">
                        <div class="text-[10px] uppercase tracking-wider text-sky-400 font-semibold">Water</div>
                        <div id="glance-water" class="text-xs font-semibold text-white tabular-nums mt-0.5">32 / 32 oz</div>
                    </button>
                    <button onclick="switchTab('rituals')" class="p-2.5 rounded-xl bg-obsidian/70 border border-borderZen/60 text-left hover:border-amberZen-400/50 transition-all active:scale-95">
                        <div class="text-[10px] uppercase tracking-wider text-amberZen-400 font-semibold">Cup Space</div>
                        <div id="glance-cup" class="text-xs font-semibold text-white truncate mt-0.5">Clear</div>
                    </button>
                    <button onclick="switchTab('rituals')" class="p-2.5 rounded-xl bg-obsidian/70 border border-borderZen/60 text-left hover:border-purple-400/50 transition-all active:scale-95">
                        <div class="text-[10px] uppercase tracking-wider text-purple-400 font-semibold">Fasting</div>
                        <div id="glance-fast" class="text-xs font-semibold text-white tabular-nums mt-0.5">8:00 PM (13h)</div>
                    </button>
                </div>
            </div>

            <!-- Morning Wake-Up Pace Selector (At Wake / 1h / 2h / 4h) -->
            <div class="rounded-2xl bg-surface border border-borderZen p-4 space-y-3">
                <div class="flex items-center justify-between gap-2">
                    <div>
                        <span class="text-[10px] font-semibold uppercase tracking-widest text-amberZen-400">Morning Pace</span>
                        <h2 class="text-sm font-semibold text-white">Wake-Up &amp; Routine Timeline</h2>
                    </div>
                    <span id="morning-pace-coffee-pill" class="px-2.5 py-1 rounded-full text-[11px] font-semibold bg-amberZen-500/15 text-amberZen-300 border border-amberZen-400/40 shrink-0">Coffee 11:00 AM</span>
                </div>

                <!-- 4 Preset Buttons -->
                <div class="grid grid-cols-4 gap-1.5">
                    <button onclick="selectMorningPreset('0h')" data-mpreset="0h" class="morning-preset-btn py-2 px-1.5 rounded-xl border text-center transition-all active:scale-95 bg-surfaceLight border-borderZen text-gray-400">
                        <div class="text-xs font-semibold">At Wake</div>
                        <div class="text-[10px] opacity-80">5:00 AM</div>
                    </button>
                    <button onclick="selectMorningPreset('1h')" data-mpreset="1h" class="morning-preset-btn py-2 px-1.5 rounded-xl border text-center transition-all active:scale-95 bg-surfaceLight border-borderZen text-gray-400">
                        <div class="text-xs font-semibold">1 Hour</div>
                        <div class="text-[10px] opacity-80">5:00 AM</div>
                    </button>
                    <button onclick="selectMorningPreset('2h')" data-mpreset="2h" class="morning-preset-btn py-2 px-1.5 rounded-xl border text-center transition-all active:scale-95 bg-surfaceLight border-borderZen text-gray-400">
                        <div class="text-xs font-semibold">2 Hours</div>
                        <div class="text-[10px] opacity-80">4:00 AM</div>
                    </button>
                    <button onclick="selectMorningPreset('4h')" data-mpreset="4h" class="morning-preset-btn py-2 px-1.5 rounded-xl border text-center transition-all active:scale-95 bg-sage-500/20 border-sage-400/60 text-sage-300">
                        <div class="text-xs font-semibold">4 Hours</div>
                        <div class="text-[10px] opacity-80">4:00 AM</div>
                    </button>
                </div>

                <!-- Active Timeline Breakdown -->
                <div class="rounded-xl bg-obsidian/70 border border-borderZen/70 p-3 space-y-2.5">
                    <div class="grid grid-cols-2 gap-2 text-xs">
                        <div>
                            <span class="text-[10px] uppercase tracking-wider text-gray-500 block">Wake Up</span>
                            <span id="morning-pace-wake" class="font-semibold text-white">4:00 AM</span>
                        </div>
                        <div>
                            <span class="text-[10px] uppercase tracking-wider text-gray-500 block">Wake-Up Window</span>
                            <span id="morning-pace-window" class="font-semibold text-sage-300">4 hours wake-up</span>
                        </div>
                        <div>
                            <span class="text-[10px] uppercase tracking-wider text-gray-500 block">Morning Routine</span>
                            <span id="morning-pace-routine" class="font-semibold text-gray-200">2 hrs 30 min routine</span>
                        </div>
                        <div>
                            <span class="text-[10px] uppercase tracking-wider text-gray-500 block">1/2 Cup Coffee</span>
                            <span id="morning-pace-coffee" class="font-semibold text-amberZen-300">11:00 AM</span>
                        </div>
                    </div>
                    <div class="pt-2 border-t border-borderZen/60 flex items-center gap-2">
                        <button id="morning-pace-window-btn" onclick="launchMorningWindowTimer()" class="flex-1 py-2 px-2.5 rounded-lg bg-sage-500/15 border border-sage-400/40 text-sage-300 hover:bg-sage-500/25 text-[11px] font-semibold transition-all active:scale-95">Start 4h Wake-Up Timer</button>
                        <button onclick="launchTimerFromSchedule(150, 'Morning Routine (2h 30m)')" class="flex-1 py-2 px-2.5 rounded-lg bg-surfaceLight border border-borderZen text-gray-200 hover:border-amberZen-400/50 text-[11px] font-medium transition-all active:scale-95">
                            2h 30m Routine Timer
                        </button>
                    </div>
                    <button onclick="openCalendarModal()" class="w-full py-2.5 px-3 rounded-lg bg-sky-500/15 border border-sky-400/40 text-sky-300 hover:bg-sky-500/25 text-xs font-semibold flex items-center justify-center gap-2 transition-all active:scale-95">
                        <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
                        </svg>
                        Add Schedule to Phone Calendar
                    </button>
                </div>
            </div>

            <!-- Sunday Total Rest Day Toggle Card -->
            <div class="rounded-2xl bg-surface border border-borderZen p-4 space-y-3">
                <div class="flex items-center justify-between gap-3">
                    <div>
                        <div class="text-xs font-semibold text-white">Sunday Total Rest Day</div>
                        <p class="text-[11px] text-gray-400 mt-0.5">1 day per week dedicated to complete rest &amp; unhurried presence</p>
                    </div>
                    <button id="sunday-toggle" onclick="toggleSundayMode()" role="switch" aria-checked="false" class="relative inline-flex h-6 w-11 shrink-0 cursor-pointer rounded-full border-2 border-transparent bg-surfaceLight transition-colors duration-200 focus:outline-none">
                        <span id="sunday-toggle-knob" class="pointer-events-none inline-block h-5 w-5 transform rounded-full bg-gray-400 shadow transition duration-200 translate-x-0"></span>
                    </button>
                </div>

                <!-- Active Rest Day Banner -->
                <div id="sunday-rest-banner" class="hidden rounded-xl bg-sage-900/25 border border-sage-500/35 p-3.5 space-y-2.5">
                    <div class="space-y-1">
                        <span class="text-[10px] font-semibold uppercase tracking-widest text-sage-300">Rest Day Active</span>
                        <p class="text-xs text-gray-200 leading-relaxed">
                            Put the checklist away today. Just sit, take a slow walk outside if your body wants to move, sip slowly, and enjoy unhurried time with family.
                        </p>
                    </div>
                    <button id="sunday-peek-btn" onclick="toggleSundaySchedulePreview()" class="px-3 py-1.5 rounded-lg bg-obsidian/70 border border-borderZen text-[11px] font-medium text-sage-300 hover:border-sage-400/50 transition-all">View Schedule Anyway</button>
                </div>
            </div>

            <!-- Collapsible Daily Baseline Reference -->
            <div class="rounded-2xl bg-surface border border-borderZen overflow-hidden">
                <button onclick="toggleAccordion('baseline-body', 'baseline-chevron')" class="w-full px-4 py-3.5 flex items-center justify-between text-left hover:bg-surfaceLight/50 transition-colors">
                    <div>
                        <span class="text-xs font-semibold uppercase tracking-wider text-sage-400">Daily Baseline</span>
                        <p class="text-xs text-gray-400 mt-0.5">Walking, Sitting &amp; "Just Sitting" (Thich Nhat Hanh)</p>
                    </div>
                    <svg id="baseline-chevron" class="w-5 h-5 text-gray-400 transition-transform duration-200" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"></path>
                    </svg>
                </button>
                <div id="baseline-body" class="hidden px-4 pb-4 pt-2 border-t border-borderZen/70 space-y-3 text-xs text-gray-300">
                    <p class="leading-relaxed text-gray-300">
                        <span class="text-white font-medium">Every day:</span> Walking meditation and sitting meditation (Thich Nhat Hanh emphasized walking meditation), and <span class="text-sage-300 font-medium">just sitting</span> on the floor or a chair.
                    </p>

                    <div class="space-y-2">
                        <div class="text-[10px] font-semibold uppercase tracking-widest text-gray-400">Practice Block • Core Pairing • Main Attention Drill</div>
                        <div class="p-3 rounded-xl bg-obsidian/70 border border-borderZen/60 space-y-1">
                            <div class="flex items-center justify-between gap-2">
                                <span class="font-semibold text-sage-300">Open &amp; Settle</span>
                                <span class="text-[10px] px-2 py-0.5 rounded-full bg-sage-500/15 text-sage-300">Daily • Seated Stillness</span>
                            </div>
                            <div class="text-gray-400">Softening tension and dropping into transparency.</div>
                        </div>
                        <div class="p-3 rounded-xl bg-obsidian/70 border border-borderZen/60 space-y-1">
                            <div class="flex items-center justify-between gap-2">
                                <span class="font-semibold text-sage-300">Slow Walking +</span>
                                <span class="text-[10px] px-2 py-0.5 rounded-full bg-sage-500/15 text-sage-300">Daily • Mindful Movement</span>
                            </div>
                            <div class="text-gray-400">Keeping attention steady and body relaxed under movement.</div>
                        </div>
                        <div class="p-3 rounded-xl bg-obsidian/70 border border-borderZen/60 space-y-1">
                            <div class="flex items-center justify-between gap-2">
                                <span class="font-semibold text-amberZen-300">Gatha + Mindfulness Bell</span>
                                <span class="text-[10px] px-2 py-0.5 rounded-full bg-amberZen-500/15 text-amberZen-300">30m AM • 15m Day</span>
                            </div>
                            <div class="text-gray-400">Returning to breath &amp; body when ringing — catching the analyzing mind and moving the spotlight back.</div>
                        </div>
                        <div class="p-3 rounded-xl bg-obsidian/70 border border-borderZen/60">
                            <div class="font-semibold text-gray-200">Optional: Breathwork + Stretching</div>
                            <div class="text-gray-400 mt-0.5">Add breathwork and stretching whenever helpful during the day.</div>
                        </div>
                        <div class="p-3 rounded-xl bg-obsidian/70 border border-borderZen/60">
                            <div class="font-semibold text-gray-200">Sunday: Total Rest Day</div>
                            <div class="text-gray-400 mt-0.5">Sunday (1 day per week) is a total rest day.</div>
                        </div>
                        <div class="p-3 rounded-xl bg-obsidian/70 border border-borderZen/60">
                            <div class="font-semibold text-amberZen-300">Hot Drink Spacing &amp; Slow Sipping</div>
                            <div class="text-gray-400 mt-0.5">If having a second cup of hot drink, space it out from the last one 2–3 hours. Half cups only, sipping slowly for 1 hour like Thich Nhat Hanh.</div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Main Schedule Blocks Container -->
            <div id="schedule-blocks-wrapper" class="space-y-6"><div class="space-y-2.5">
                    <div class="flex items-end justify-between px-1">
                        <div>
                            <h2 class="text-sm font-semibold uppercase tracking-wider text-sage-400">Waking Up</h2>
                            <p class="text-xs text-gray-400">Unhurried ramp into presence &amp; morning training</p>
                        </div>
                        <span class="text-xs font-medium text-gray-400 tabular-nums">11/11</span>
                    </div>
                    <div class="space-y-2.5">
                        <div onclick="toggleTask('w1')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface/60 border-sage-500/35">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all bg-sage-500 border-sage-400 text-obsidian">
                                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path></svg>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug line-through text-gray-400">Wake Up (No Snooze) → Floor Sit &amp; Slow Walk</h3>
                                    <span class="inline-block mt-1.5 px-2 py-0.5 rounded-md bg-sage-500/15 border border-sage-400/30 text-[10px] font-semibold text-sage-300">Wake: 4:00 AM</span>
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">Meditate for 5–10 minutes on the floor, then slow walking meditation outside for 5 minutes.</p>
                                    
                            <button onclick="event.stopPropagation(); launchTimerFromSchedule(10, 'Floor Sit (10m)')" class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                </svg>
                                Floor Sit (10m)
                            </button>
                        
                                    
                                </div>
                            </div>
                        </div>
                    
                        <div onclick="toggleTask('w2')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface/60 border-sage-500/35">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all bg-sage-500 border-sage-400 text-obsidian">
                                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path></svg>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug line-through text-gray-400">Wake-Up Window, Just Sitting &amp; Cool Water</h3>
                                    <span class="inline-block mt-1.5 px-2 py-0.5 rounded-md bg-sage-500/15 border border-sage-400/30 text-[10px] font-semibold text-sage-300">4 Hours Wake-Up (4:00 AM)</span>
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">Let self wake up before continuing (1–4 hours based on your selected Morning Pace). Sit on bed or chair ("just sitting") and hydrate with cool tap water (16–32 oz).</p>
                                    
                            <button onclick="event.stopPropagation(); switchTab('rituals')" class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                </svg>
                                Track Water
                            </button>
                        
                                    
                                </div>
                            </div>
                        </div>
                    
                        <div onclick="toggleTask('w3')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface/60 border-sage-500/35">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all bg-sage-500 border-sage-400 text-obsidian">
                                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path></svg>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug line-through text-gray-400">Energizing Breathwork &amp; PT Staging</h3>
                                    
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">Perform 3–5 minutes of waking energizing breathing exercise to clear grogginess. Wash face/head, brush teeth, dress in PT gear, stage your water, pack, or timer for morning training, and get present.</p>
                                    
                            <button onclick="event.stopPropagation(); launchBreathFromSchedule('energize', 5)" class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                </svg>
                                Wake-Up Breath
                            </button>
                        
                                    
                                </div>
                            </div>
                        </div>
                    
                        <div onclick="toggleTask('w4')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface/60 border-sage-500/35">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all bg-sage-500 border-sage-400 text-obsidian">
                                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path></svg>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug line-through text-gray-400">4-Minute Peaceful Warrior Workout</h3>
                                    
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">Get present and complete the 4-minute Peaceful Warrior Workout.</p>
                                    
                            <button onclick="event.stopPropagation(); launchTimerFromSchedule(4, '4m Timer')" class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                </svg>
                                4m Timer
                            </button>
                        
                                    
                                </div>
                            </div>
                        </div>
                    
                        <div onclick="toggleTask('w5')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface/60 border-sage-500/35">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all bg-sage-500 border-sage-400 text-obsidian">
                                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path></svg>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug line-through text-gray-400">10-Step Stretches &amp; Joint Rotations</h3>
                                    
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">Complete stretches 1–10 in order, then joint movements (rotation 2–3 each way, each joint).</p>
                                    
                                    
                            <div class="mt-2.5">
                                <button onclick="event.stopPropagation(); toggleStretchesDrawer()" class="inline-flex items-center gap-2 px-3 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                    <span>Open 10 Stretches + Joints</span>
                                    <span class="px-1.5 py-0.5 rounded-md bg-sage-500/15 text-[10px] tabular-nums">0/11</span>
                                </button>
                                <div class="hidden mt-2.5 space-y-1.5 pt-2 border-t border-borderZen/60">
                                    
                                <button onclick="event.stopPropagation(); toggleStretch(0)" class="w-full flex items-center gap-2.5 px-3 py-2 rounded-xl text-left transition-all bg-obsidian/60 text-gray-300 hover:bg-obsidian">
                                    <span class="w-4 h-4 rounded-md border flex items-center justify-center shrink-0 border-borderZen">
                                        
                                    </span>
                                    <span class="text-xs ">1. Standing Back Extension</span>
                                </button>
                            
                                <button onclick="event.stopPropagation(); toggleStretch(1)" class="w-full flex items-center gap-2.5 px-3 py-2 rounded-xl text-left transition-all bg-obsidian/60 text-gray-300 hover:bg-obsidian">
                                    <span class="w-4 h-4 rounded-md border flex items-center justify-center shrink-0 border-borderZen">
                                        
                                    </span>
                                    <span class="text-xs ">2. Overhead Reach &amp; Side Bend</span>
                                </button>
                            
                                <button onclick="event.stopPropagation(); toggleStretch(2)" class="w-full flex items-center gap-2.5 px-3 py-2 rounded-xl text-left transition-all bg-obsidian/60 text-gray-300 hover:bg-obsidian">
                                    <span class="w-4 h-4 rounded-md border flex items-center justify-center shrink-0 border-borderZen">
                                        
                                    </span>
                                    <span class="text-xs ">3. Chest &amp; Shoulder Opener</span>
                                </button>
                            
                                <button onclick="event.stopPropagation(); toggleStretch(3)" class="w-full flex items-center gap-2.5 px-3 py-2 rounded-xl text-left transition-all bg-obsidian/60 text-gray-300 hover:bg-obsidian">
                                    <span class="w-4 h-4 rounded-md border flex items-center justify-center shrink-0 border-borderZen">
                                        
                                    </span>
                                    <span class="text-xs ">4. Abdominal Stretch</span>
                                </button>
                            
                                <button onclick="event.stopPropagation(); toggleStretch(4)" class="w-full flex items-center gap-2.5 px-3 py-2 rounded-xl text-left transition-all bg-obsidian/60 text-gray-300 hover:bg-obsidian">
                                    <span class="w-4 h-4 rounded-md border flex items-center justify-center shrink-0 border-borderZen">
                                        
                                    </span>
                                    <span class="text-xs ">5. Lying Single Knee-to-Chest</span>
                                </button>
                            
                                <button onclick="event.stopPropagation(); toggleStretch(5)" class="w-full flex items-center gap-2.5 px-3 py-2 rounded-xl text-left transition-all bg-obsidian/60 text-gray-300 hover:bg-obsidian">
                                    <span class="w-4 h-4 rounded-md border flex items-center justify-center shrink-0 border-borderZen">
                                        
                                    </span>
                                    <span class="text-xs ">6. Lying Double Knee-to-Chest</span>
                                </button>
                            
                                <button onclick="event.stopPropagation(); toggleStretch(6)" class="w-full flex items-center gap-2.5 px-3 py-2 rounded-xl text-left transition-all bg-obsidian/60 text-gray-300 hover:bg-obsidian">
                                    <span class="w-4 h-4 rounded-md border flex items-center justify-center shrink-0 border-borderZen">
                                        
                                    </span>
                                    <span class="text-xs ">7. Happy Baby</span>
                                </button>
                            
                                <button onclick="event.stopPropagation(); toggleStretch(7)" class="w-full flex items-center gap-2.5 px-3 py-2 rounded-xl text-left transition-all bg-obsidian/60 text-gray-300 hover:bg-obsidian">
                                    <span class="w-4 h-4 rounded-md border flex items-center justify-center shrink-0 border-borderZen">
                                        
                                    </span>
                                    <span class="text-xs ">8. Seated Single-Leg Hamstring Stretch</span>
                                </button>
                            
                                <button onclick="event.stopPropagation(); toggleStretch(8)" class="w-full flex items-center gap-2.5 px-3 py-2 rounded-xl text-left transition-all bg-obsidian/60 text-gray-300 hover:bg-obsidian">
                                    <span class="w-4 h-4 rounded-md border flex items-center justify-center shrink-0 border-borderZen">
                                        
                                    </span>
                                    <span class="text-xs ">9. Butterfly Stretch</span>
                                </button>
                            
                                <button onclick="event.stopPropagation(); toggleStretch(9)" class="w-full flex items-center gap-2.5 px-3 py-2 rounded-xl text-left transition-all bg-obsidian/60 text-gray-300 hover:bg-obsidian">
                                    <span class="w-4 h-4 rounded-md border flex items-center justify-center shrink-0 border-borderZen">
                                        
                                    </span>
                                    <span class="text-xs ">10. Standing Forward Fold → Quad &amp; Calf Stretch</span>
                                </button>
                            
                                <button onclick="event.stopPropagation(); toggleStretch(10)" class="w-full flex items-center gap-2.5 px-3 py-2 rounded-xl text-left transition-all bg-obsidian/60 text-gray-300 hover:bg-obsidian">
                                    <span class="w-4 h-4 rounded-md border flex items-center justify-center shrink-0 border-borderZen">
                                        
                                    </span>
                                    <span class="text-xs ">Joint Movements: Rotation 2–3 each way, each joint</span>
                                </button>
                            
                                </div>
                            </div>
                        
                                </div>
                            </div>
                        </div>
                    
                        <div onclick="toggleTask('w6')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface/60 border-sage-500/35">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all bg-sage-500 border-sage-400 text-obsidian">
                                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path></svg>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug line-through text-gray-400">Siu Lim Tao</h3>
                                    
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">Slow, rooted Siu Lim Tao form practice while the body is warm and joints are open.</p>
                                    
                            <button onclick="event.stopPropagation(); launchTimerFromSchedule(10, '10m Form')" class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                </svg>
                                10m Form
                            </button>
                        
                                    
                                </div>
                            </div>
                        </div>
                    
                        <div onclick="toggleTask('w7')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface/60 border-sage-500/35">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all bg-sage-500 border-sage-400 text-obsidian">
                                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path></svg>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug line-through text-gray-400">Meditation (20–30 Min) + Slow Walking Meditation</h3>
                                    
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">Meditation for 20–30 minutes (softening tension and dropping into transparency), followed by slow walking meditation.</p>
                                    
                            <button onclick="event.stopPropagation(); launchTimerFromSchedule(25, '25m Sit')" class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                </svg>
                                25m Sit
                            </button>
                        
                                    
                                </div>
                            </div>
                        </div>
                    
                        <div onclick="toggleTask('w8')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface/60 border-sage-500/35">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all bg-sage-500 border-sage-400 text-obsidian">
                                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path></svg>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug line-through text-gray-400">Enjoy 1/2 Cup of Tea or Coffee (1/2 Hr After Meals)</h3>
                                    <span class="inline-block mt-1.5 px-2 py-0.5 rounded-md bg-amberZen-500/15 border border-amberZen-400/30 text-[10px] font-semibold text-amberZen-300">Target Coffee: 11:00 AM</span>
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">Enjoy 1/2 hour after meals. Half cup only, sipping slowly for 1 hour like Thich Nhat Hanh. Switch your Mindfulness Bell to 15-minute intervals for the rest of the day.</p>
                                    
                            <button onclick="event.stopPropagation(); switchTab('rituals')" class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                </svg>
                                1h Sip Timer
                            </button>
                        
                                    
                                </div>
                            </div>
                        </div>
                    
                        <div onclick="toggleTask('w9')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface/60 border-sage-500/35">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all bg-sage-500 border-sage-400 text-obsidian">
                                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path></svg>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug line-through text-gray-400">5–10 Min Walking &amp; Nasal Down-Regulation Breathing</h3>
                                    
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">5–10 minutes of walking with calm nasal down-regulation breathing.</p>
                                    
                            <button onclick="event.stopPropagation(); launchTimerFromSchedule(10, '10m Walk')" class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                </svg>
                                10m Walk
                            </button>
                        
                                    
                                </div>
                            </div>
                        </div>
                    
                        <div onclick="toggleTask('w10')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface/60 border-sage-500/35">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all bg-sage-500 border-sage-400 text-obsidian">
                                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path></svg>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug line-through text-gray-400">Police Call &amp; Inspection (15–20 Min)</h3>
                                    
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">15–20 minutes of strict environment discipline: make your rack (bed), square away gear, clear dishes, and reset your living space.</p>
                                    
                            <button onclick="event.stopPropagation(); launchTimerFromSchedule(15, '15m Police Call')" class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                </svg>
                                15m Police Call
                            </button>
                        
                                    
                                </div>
                            </div>
                        </div>
                    
                        <div onclick="toggleTask('w11')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface/60 border-sage-500/35">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all bg-sage-500 border-sage-400 text-obsidian">
                                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path></svg>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug line-through text-gray-400">Nature Walk / Fresh Air &amp; Daily Business</h3>
                                    
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">Step outside for a short walk or fresh air if your body wants to move, do some slow walking meditation in nature, and take care of daily business.</p>
                                    
                            <button onclick="event.stopPropagation(); launchTimerFromSchedule(10, '10m Nature Walk')" class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                </svg>
                                10m Nature Walk
                            </button>
                        
                                    
                                </div>
                            </div>
                        </div>
                    </div>
                </div><div class="space-y-2.5">
                    <div class="flex items-end justify-between px-1">
                        <div>
                            <h2 class="text-sm font-semibold uppercase tracking-wider text-amberZen-400">Midday</h2>
                            <p class="text-xs text-gray-400">Nourish, deep relaxation &amp; spaced sipping</p>
                        </div>
                        <span class="text-xs font-medium text-gray-400 tabular-nums">4/4</span>
                    </div>
                    <div class="space-y-2.5">
                        <div onclick="toggleTask('m1')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface/60 border-sage-500/35">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all bg-sage-500 border-sage-400 text-obsidian">
                                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path></svg>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug line-through text-gray-400">Eat Lunch When Hungry</h3>
                                    
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">Eat lunch when you are hungry — mindful and unhurried.</p>
                                    
                                    
                                </div>
                            </div>
                        </div>
                    
                        <div onclick="toggleTask('m2')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface/60 border-sage-500/35">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all bg-sage-500 border-sage-400 text-obsidian">
                                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path></svg>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug line-through text-gray-400">Deep Relaxation (60 Minutes)</h3>
                                    
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">Deep relaxation for 60 minutes, then take care of daily business.</p>
                                    
                            <button onclick="event.stopPropagation(); launchTimerFromSchedule(60, '60m Deep Rest')" class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                </svg>
                                60m Deep Rest
                            </button>
                        
                                    
                                </div>
                            </div>
                        </div>
                    
                        <div onclick="toggleTask('m3')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface/60 border-sage-500/35">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all bg-sage-500 border-sage-400 text-obsidian">
                                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path></svg>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug line-through text-gray-400">Enjoy 1/2 Cup Warm Tea or Coffee (1 Hr After Meals)</h3>
                                    
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">Enjoy 1/2 cup warm tea or coffee 1 hour after meals. Space 2–3 hours from your last cup and sip slowly for 1 hour like Thich Nhat Hanh.</p>
                                    
                            <button onclick="event.stopPropagation(); switchTab('rituals')" class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                </svg>
                                Check Spacing
                            </button>
                        
                                    
                                </div>
                            </div>
                        </div>
                    
                        <div onclick="toggleTask('m4')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface/60 border-sage-500/35">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all bg-sage-500 border-sage-400 text-obsidian">
                                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path></svg>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug line-through text-gray-400">Take Care of Daily Business</h3>
                                    
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">Take care of daily business with steady, unhurried focus.</p>
                                    
                                    
                                </div>
                            </div>
                        </div>
                    </div>
                </div><div class="space-y-2.5">
                    <div class="flex items-end justify-between px-1">
                        <div>
                            <h2 class="text-sm font-semibold uppercase tracking-wider text-purple-400">Evening</h2>
                            <p class="text-xs text-gray-400">Dinner, fasting, breathwork, study &amp; wind-down</p>
                        </div>
                        <span class="text-xs font-medium text-gray-400 tabular-nums">1/4</span>
                    </div>
                    <div class="space-y-2.5">
                        <div onclick="toggleTask('e1')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface/60 border-sage-500/35">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all bg-sage-500 border-sage-400 text-obsidian">
                                    <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path></svg>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug line-through text-gray-400">Family Dinner &amp; Intermittent Fasting (8:00 PM)</h3>
                                    
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">Family dinner, then start intermittent fasting after dinner. Go to bed lightly hungry (start at 8:00 PM — 13 hour or 16 hour fast).</p>
                                    
                            <button onclick="event.stopPropagation(); switchTab('rituals')" class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                </svg>
                                Fast Tracker
                            </button>
                        
                                    
                                </div>
                            </div>
                        </div>
                    
                        <div onclick="toggleTask('e2')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface border-borderZen hover:border-borderZen/90">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all border-borderZen bg-obsidian/60">
                                    
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug text-gray-100">Evening Wind-Down Breathing (5–10 Min)</h3>
                                    
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">Use breathing exercise 4/6, 6/9, or 10/15 for 5–10 minutes to settle the nervous system.</p>
                                    
                            <button onclick="event.stopPropagation(); launchBreathFromSchedule('4-6', 5)" class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                </svg>
                                4/6 Breathing
                            </button>
                        
                                    
                                </div>
                            </div>
                        </div>
                    
                        <div onclick="toggleTask('e3')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface border-borderZen hover:border-borderZen/90">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all border-borderZen bg-obsidian/60">
                                    
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug text-gray-100">Dharma Talk / Study Time</h3>
                                    
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">Study time: listen to a dharma talk or study from Thich Nhat Hanh or other mindful teachings.</p>
                                    
                            <button onclick="event.stopPropagation(); launchTimerFromSchedule(20, '20m Study')" class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                </svg>
                                20m Study
                            </button>
                        
                                    
                                </div>
                            </div>
                        </div>
                    
                        <div onclick="toggleTask('e4')" class="cursor-pointer rounded-2xl p-4 border transition-all bg-surface border-borderZen hover:border-borderZen/90">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all border-borderZen bg-obsidian/60">
                                    
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug text-gray-100">Relax with family &amp; loved ones &amp; Wind Down</h3>
                                    
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">Relax, spend unhurried time with family &amp; loved ones, and wind down for restful sleep.</p>
                                    
                                    
                                </div>
                            </div>
                        </div>
                    </div>
                </div></div>

            <!-- Reset Today's Checkboxes -->
            <div class="pt-2 flex justify-center">
                <button onclick="openResetModal()" class="px-4 py-2.5 rounded-xl text-xs font-medium text-gray-400 hover:text-gray-200 hover:bg-surfaceLight border border-transparent hover:border-borderZen transition-all">
                    Reset Today's Progress
                </button>
            </div>
        </section>

        <!-- ================================================================ -->
        <!-- TAB 2: MINDFULNESS BELL & PRACTICE TIMERS                        -->
        <!-- ================================================================ -->
        <section id="tab-timers" class="space-y-5">

            <!-- Repeating Mindfulness Bell Card -->
            <div class="rounded-2xl bg-surface border border-borderZen p-5 space-y-4">
                <div class="flex items-center justify-between">
                    <div>
                        <span class="text-[11px] font-semibold uppercase tracking-wider text-amberZen-400">Repeating Bell</span>
                        <h2 class="text-lg font-semibold text-white">Mindfulness Bell</h2>
                    </div>
                    <span id="bell-status-badge" class="px-2.5 py-1 rounded-full text-[11px] font-medium bg-amberZen-500/20 text-amberZen-300 border border-amberZen-400/50">Active</span>
                </div>

                <div class="text-center py-4 relative">
                    <div id="bell-ripple-container" class="absolute inset-0 flex items-center justify-center pointer-events-none"></div>
                    <div id="bell-main-display" class="text-5xl font-light tracking-tight text-amberZen-300 tabular-nums">03:39</div>
                    <p class="text-xs text-gray-400 mt-2">Return to breath &amp; body with 3 slow deep breaths</p>
                    <p class="text-[11px] text-amberZen-300/80 mt-1">Suggested rhythm: 30m in the morning • 15m after coffee</p>
                </div>

                <!-- Interval Picker -->
                <div class="flex items-center justify-center gap-2">
                    <button onclick="setBellInterval(10)" data-bell-min="10" class="bell-min-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-surfaceLight text-gray-400 border border-borderZen">10m</button>
                    <button onclick="setBellInterval(15)" data-bell-min="15" class="bell-min-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-amberZen-500/20 text-amberZen-300 border border-amberZen-400/50">15m</button>
                    <button onclick="setBellInterval(20)" data-bell-min="20" class="bell-min-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-surfaceLight text-gray-400 border border-borderZen">20m</button>
                    <button onclick="setBellInterval(30)" data-bell-min="30" class="bell-min-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-surfaceLight text-gray-400 border border-borderZen">30m</button>
                </div>

                <!-- Bell Controls -->
                <div class="grid grid-cols-3 gap-2.5 pt-1">
                    <button id="bell-start-btn" onclick="toggleMindfulnessBell()" class="col-span-2 py-3 rounded-xl bg-amberZen-500 hover:bg-amberZen-400 text-obsidian font-semibold text-sm transition-all active:scale-95">Pause Bell</button>
                    <button onclick="inviteBell(true)" class="py-3 rounded-xl bg-surfaceLight hover:bg-borderZen text-amberZen-300 border border-borderZen font-medium text-sm transition-all active:scale-95">
                        Ring Now
                    </button>
                </div>

                <!-- Keep Screen Awake Toggle -->
                <div class="pt-2 border-t border-borderZen/70 flex items-center justify-between gap-3">
                    <div>
                        <p class="text-xs font-medium text-gray-200">Keep Screen Awake</p>
                        <p id="wakelock-subtext" class="text-[11px] text-gray-400">Helps the bell ring on time while open</p>
                    </div>
                    <button id="wakelock-toggle" onclick="toggleWakeLock()" role="switch" aria-checked="false" class="relative inline-flex h-6 w-11 shrink-0 cursor-pointer rounded-full border-2 border-transparent bg-surfaceLight transition-colors duration-200 focus:outline-none">
                        <span id="wakelock-knob" class="pointer-events-none inline-block h-5 w-5 transform rounded-full bg-gray-400 shadow transition duration-200 translate-x-0"></span>
                    </button>
                </div>
            </div>

            <!-- Single-Task Practice Timer Card -->
            <div class="rounded-2xl bg-surface border border-borderZen p-5 space-y-5">
                <div class="flex items-center justify-between">
                    <div>
                        <span class="text-[11px] font-semibold uppercase tracking-wider text-sage-400">Single-Task Container</span>
                        <h2 id="practice-timer-label" class="text-lg font-semibold text-white">Practice Timer</h2>
                    </div>
                    <button onclick="resetPracticeTimer()" class="text-xs text-gray-400 hover:text-white px-2.5 py-1.5 rounded-lg bg-surfaceLight border border-borderZen">
                        Reset
                    </button>
                </div>

                <!-- Circular Timer Display -->
                <div class="relative w-52 h-52 mx-auto flex items-center justify-center">
                    <svg class="w-full h-full -rotate-90" viewBox="0 0 120 120">
                        <circle cx="60" cy="60" r="52" fill="none" stroke="#1c2421" stroke-width="6"></circle>
                        <circle id="practice-ring" cx="60" cy="60" r="52" fill="none" stroke="#34d399" stroke-width="6" stroke-linecap="round" stroke-dasharray="326.73" stroke-dashoffset="0" class="transition-all duration-300" style="stroke-dashoffset: 0;"></circle>
                    </svg>
                    <div class="absolute inset-0 flex flex-col items-center justify-center px-4 text-center">
                        <span id="practice-time-display" class="text-4xl font-light text-white tabular-nums tracking-tight">20:00</span>
                        <span id="practice-sublabel" class="text-xs text-gray-400 mt-1 truncate max-w-full">Seated Meditation</span>
                    </div>
                </div>

                <!-- Start / Pause Button -->
                <div class="flex items-center gap-2">
                    <button onclick="adjustPracticeMinutes(-1)" class="px-3.5 py-3.5 rounded-xl bg-surfaceLight border border-borderZen text-gray-300 hover:text-white text-xs font-semibold active:scale-95 transition-all">-1m</button>
                    <button id="practice-start-btn" onclick="togglePracticeTimer()" class="flex-1 py-3.5 rounded-xl bg-sage-500 hover:bg-sage-400 text-obsidian font-semibold text-sm transition-all active:scale-95">Start Practice Block</button>
                    <button onclick="adjustPracticeMinutes(1)" class="px-3.5 py-3.5 rounded-xl bg-surfaceLight border border-borderZen text-gray-300 hover:text-white text-xs font-semibold active:scale-95 transition-all">+1m</button>
                </div>

                <!-- Schedule-Matched Presets -->
                <div>
                    <p class="text-[11px] font-semibold uppercase tracking-wider text-gray-400 mb-2.5">Schedule Presets</p>
                    <div class="grid grid-cols-2 sm:grid-cols-3 gap-2">
                        <button onclick="selectPracticePreset(4, 'Peaceful Warrior Workout')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">4 min</div>
                            <div class="text-[11px] text-gray-400 truncate">Peaceful Warrior</div>
                        </button>
                        <button onclick="selectPracticePreset(5, 'Slow Walking Outside')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">5 min</div>
                            <div class="text-[11px] text-gray-400 truncate">Slow Walk / Breath</div>
                        </button>
                        <button onclick="selectPracticePreset(10, 'Wake-Up Floor Sit')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">10 min</div>
                            <div class="text-[11px] text-gray-400 truncate">Morning Floor Sit</div>
                        </button>
                        <button onclick="selectPracticePreset(15, 'Police Call &amp; Inspection')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">15 min</div>
                            <div class="text-[11px] text-gray-400 truncate">Police Call</div>
                        </button>
                        <button onclick="selectPracticePreset(20, 'Seated Meditation')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">20 min</div>
                            <div class="text-[11px] text-gray-400 truncate">Main Sit (Min)</div>
                        </button>
                        <button onclick="selectPracticePreset(30, 'Seated Meditation')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">30 min</div>
                            <div class="text-[11px] text-gray-400 truncate">Main Sit (Full)</div>
                        </button>
                        <button onclick="selectPracticePreset(60, 'Midday Deep Relaxation')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">60 min</div>
                            <div class="text-[11px] text-gray-400 truncate">Deep Relaxation</div>
                        </button>
                        <button onclick="selectPracticePreset(60, 'Wake-Up Window (1h)')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">1 hr</div>
                            <div class="text-[11px] text-gray-400 truncate">Wake-Up Window</div>
                        </button>
                        <button onclick="selectPracticePreset(120, 'Wake-Up Window (2h)')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">2 hrs</div>
                            <div class="text-[11px] text-gray-400 truncate">Wake-Up Window</div>
                        </button>
                        <button onclick="selectPracticePreset(240, 'Wake-Up Window (4h)')" class="p-2.5 rounded-xl bg-surfaceLight border border-borderZen hover:border-sage-400/50 text-left transition-all active:scale-95">
                            <div class="text-sm font-semibold text-white">4 hrs</div>
                            <div class="text-[11px] text-gray-400 truncate">Wake-Up Window</div>
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================ -->
        <!-- TAB 3: BREATHWORK PACER                                          -->
        <!-- ================================================================ -->
        <section id="tab-breath" class="hidden space-y-5">
            <div class="rounded-2xl bg-surface border border-borderZen p-5 space-y-5">
                <div class="flex items-center justify-between">
                    <div>
                        <span class="text-[11px] font-semibold uppercase tracking-wider text-sage-400">Guided Pacer</span>
                        <h2 class="text-lg font-semibold text-white">Breathwork</h2>
                    </div>
                    <span id="breath-session-remaining" class="text-sm font-medium text-sage-300 tabular-nums">05:00</span>
                </div>

                <!-- Ratio Selector -->
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
                    <button onclick="selectBreathMode('4-6')" data-breath="4-6" class="breath-mode-btn p-2.5 rounded-xl border text-center transition-all bg-sage-500/20 border-sage-400/60 text-sage-300">
                        <div class="text-sm font-semibold">4 / 6</div>
                        <div class="text-[10px] opacity-80">Wind-Down</div>
                    </button>
                    <button onclick="selectBreathMode('6-9')" data-breath="6-9" class="breath-mode-btn p-2.5 rounded-xl border text-center transition-all bg-surfaceLight border-borderZen text-gray-400">
                        <div class="text-sm font-semibold">6 / 9</div>
                        <div class="text-[10px] opacity-80">Deep Calm</div>
                    </button>
                    <button onclick="selectBreathMode('10-15')" data-breath="10-15" class="breath-mode-btn p-2.5 rounded-xl border text-center transition-all bg-surfaceLight border-borderZen text-gray-400">
                        <div class="text-sm font-semibold">10 / 15</div>
                        <div class="text-[10px] opacity-80">Extended</div>
                    </button>
                    <button onclick="selectBreathMode('energize')" data-breath="energize" class="breath-mode-btn p-2.5 rounded-xl border text-center transition-all bg-surfaceLight border-borderZen text-gray-400">
                        <div class="text-sm font-semibold">2 / 2</div>
                        <div class="text-[10px] opacity-80">Wake-Up</div>
                    </button>
                </div>

                <!-- Visual Breathing Orb -->
                <div class="py-8 flex flex-col items-center justify-center relative">
                    <div class="w-52 h-52 rounded-full border border-borderZen/70 flex items-center justify-center relative bg-obsidian/50">
                        <div id="breath-orb" class="w-28 h-28 rounded-full bg-sage-500/25 border-2 border-sage-400/70 shadow-[0_0_30px_rgba(16,185,129,0.2)] flex flex-col items-center justify-center" style="transform: scale(0.85);">
                            <span id="breath-phase-text" class="text-sm font-semibold uppercase tracking-widest text-white">Ready</span>
                            <span id="breath-count-text" class="text-3xl font-light text-sage-300 tabular-nums mt-0.5">—</span>
                        </div>
                    </div>
                    <p id="breath-cue-note" class="text-xs text-gray-400 mt-4 text-center">Inhale gently through the nose for 4s, exhale slowly for 6s.</p>
                </div>

                <!-- Session Length -->
                <div class="flex items-center justify-center gap-2">
                    <span class="text-xs text-gray-400 mr-1">Session:</span>
                    <button onclick="setBreathDuration(3)" data-bdur="3" class="breath-dur-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-surfaceLight text-gray-400 border border-borderZen">3 min</button>
                    <button onclick="setBreathDuration(5)" data-bdur="5" class="breath-dur-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-sage-500/20 text-sage-300 border border-sage-400/50">5 min</button>
                    <button onclick="setBreathDuration(10)" data-bdur="10" class="breath-dur-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-surfaceLight text-gray-400 border border-borderZen">10 min</button>
                </div>

                <!-- Start / Stop -->
                <button id="breath-start-btn" onclick="toggleBreathSession()" class="w-full py-3.5 rounded-xl bg-sage-500 hover:bg-sage-400 text-obsidian font-semibold text-sm transition-all active:scale-95">Start Breathing Session</button>
            </div>
        </section>

        <!-- ================================================================ -->
        <!-- TAB 4: RITUALS (WATER, 1-HR SIPPING/SPACING, INTERMITTENT FAST)  -->
        <!-- ================================================================ -->
        <section id="tab-rituals" class="hidden space-y-5">

            <!-- 1. Morning Cool Tap Water Hydration (16-32 oz) -->
            <div class="rounded-2xl bg-surface border border-borderZen p-5 space-y-4">
                <div class="flex items-center justify-between">
                    <div>
                        <span class="text-[11px] font-semibold uppercase tracking-wider text-sky-400">Morning Wake-Up Window</span>
                        <h2 class="text-base font-semibold text-white">Cool Tap Water Hydration</h2>
                    </div>
                    <div class="text-right">
                        <span id="water-oz-display" class="text-2xl font-semibold text-sky-300 tabular-nums">32</span>
                        <span class="text-xs text-gray-400">/ 32 oz</span>
                    </div>
                </div>

                <div class="relative pt-1">
                    <div class="h-3 bg-surfaceLight rounded-full overflow-hidden border border-borderZen">
                        <div id="water-bar" class="h-full bg-gradient-to-r from-sky-600 to-sky-400 rounded-full transition-all duration-300" style="width: 100%;"></div>
                    </div>
                    <div class="flex justify-between text-[10px] text-gray-400 mt-1.5">
                        <span>0 oz</span>
                        <span class="text-sky-300 font-medium">16 oz Min</span>
                        <span>32 oz Goal</span>
                    </div>
                </div>

                <div class="grid grid-cols-4 gap-2">
                    <button onclick="adjustWater(4)" class="py-2.5 rounded-xl bg-sky-500/15 border border-sky-400/40 text-sky-300 text-xs font-semibold hover:bg-sky-500/25 active:scale-95 transition-all">+4 oz</button>
                    <button onclick="adjustWater(8)" class="py-2.5 rounded-xl bg-sky-500/20 border border-sky-400/50 text-sky-200 text-xs font-semibold hover:bg-sky-500/30 active:scale-95 transition-all">+8 oz</button>
                    <button onclick="adjustWater(-4)" class="py-2.5 rounded-xl bg-surfaceLight border border-borderZen text-gray-300 text-xs font-medium hover:text-white active:scale-95 transition-all">-4 oz</button>
                    <button onclick="resetWater()" class="py-2.5 rounded-xl bg-surfaceLight border border-borderZen text-gray-400 text-xs font-medium hover:text-white active:scale-95 transition-all">Reset</button>
                </div>
            </div>

            <!-- 2. 1/2 Cup Hot Drink — 1 Hour Sipping & 2-3 Hour Spacing -->
            <div class="rounded-2xl bg-surface border border-borderZen p-5 space-y-4">
                <div class="flex items-start justify-between gap-2">
                    <div>
                        <span class="text-[11px] font-semibold uppercase tracking-wider text-amberZen-400">Thich Nhat Hanh Tea / Coffee</span>
                        <h2 class="text-base font-semibold text-white">1/2 Cup — 1 Hour Sipping</h2>
                    </div>
                    <div class="flex items-center gap-2">
                        <span id="cup-count-badge" class="px-2.5 py-1 rounded-full text-[11px] font-medium bg-surfaceLight text-gray-300 border border-borderZen">0 cups today</span>
                        <button onclick="resetCups()" class="px-2 py-1 rounded-lg text-[11px] text-gray-400 hover:text-white bg-surfaceLight border border-borderZen active:scale-95 transition-all" title="Reset today's cup log">Reset</button>
                    </div>
                </div>

                <!-- 1-Hour Slow Sipping Countdown -->
                <div class="p-4 rounded-xl bg-obsidian/70 border border-borderZen space-y-3">
                    <div class="flex items-center justify-between gap-2">
                        <div>
                            <div class="text-xs text-gray-400">Slow Sipping Pace</div>
                            <div id="sip-time-display" class="text-3xl font-light text-amberZen-300 tabular-nums mt-0.5">60:00</div>
                        </div>
                        <div class="flex items-center gap-2">
                            <button id="sip-start-btn" onclick="toggleSipTimer()" class="px-3.5 py-2.5 rounded-xl bg-amberZen-500 hover:bg-amberZen-400 text-obsidian text-xs font-semibold transition-all active:scale-95">Start 1h Sip</button>
                            <button onclick="finishCupNow(false)" class="px-3 py-2.5 rounded-xl bg-surfaceLight border border-borderZen text-gray-200 hover:border-amberZen-400/50 text-xs font-medium transition-all active:scale-95">
                                Log Cup
                            </button>
                        </div>
                    </div>
                    <div class="h-2 bg-surfaceLight rounded-full overflow-hidden">
                        <div id="sip-progress-bar" class="h-full bg-gradient-to-r from-amberZen-500 to-amberZen-300 rounded-full transition-all duration-300" style="width: 0%"></div>
                    </div>
                </div>

                <!-- Spacing Status (2-3 Hours Between Cups) -->
                <div class="p-3.5 rounded-xl bg-surfaceLight/60 border border-borderZen space-y-1.5">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-medium text-gray-300">2–3 Hour Spacing Tracker</span>
                        <span id="spacing-status-pill" class="text-[11px] font-semibold px-2 py-0.5 rounded-full bg-sage-500/20 text-sage-300">Clear for Cup</span>
                    </div>
                    <p id="spacing-detail-text" class="text-xs text-gray-400">No cup logged yet today. Remember: 1/2 hour after breakfast or 1 hour after midday meal.</p>
                </div>
            </div>

            <!-- 3. Intermittent Fasting (8:00 PM Start, 13h / 16h) -->
            <div class="rounded-2xl bg-surface border border-borderZen p-5 space-y-4">
                <div class="flex items-center justify-between">
                    <div>
                        <span class="text-[11px] font-semibold uppercase tracking-wider text-purple-400">Evening Discipline</span>
                        <h2 class="text-base font-semibold text-white">Intermittent Fasting</h2>
                    </div>
                    <!-- 13h vs 16h Toggle -->
                    <div class="flex rounded-xl bg-obsidian p-1 border border-borderZen">
                        <button onclick="setFastGoal(13)" data-fast-hrs="13" class="fast-goal-btn px-3 py-1 rounded-lg text-xs font-semibold bg-purple-500/25 text-purple-300 transition-all">13h</button>
                        <button onclick="setFastGoal(16)" data-fast-hrs="16" class="fast-goal-btn px-3 py-1 rounded-lg text-xs font-semibold text-gray-400 transition-all">16h</button>
                    </div>
                </div>

                <div class="p-4 rounded-xl bg-obsidian/70 border border-borderZen space-y-3">
                    <div class="flex items-baseline justify-between">
                        <div>
                            <div class="text-xs text-gray-400">Time Fasted</div>
                            <div id="fast-elapsed-display" class="text-3xl font-light text-white tabular-nums mt-0.5">00:00:00</div>
                        </div>
                        <div class="text-right">
                            <div class="text-xs text-gray-400">Target Break-Fast</div>
                            <div id="fast-target-time" class="text-sm font-semibold text-purple-300 mt-0.5">9:00 AM</div>
                        </div>
                    </div>

                    <div class="h-2.5 bg-surfaceLight rounded-full overflow-hidden">
                        <div id="fast-progress-bar" class="h-full bg-gradient-to-r from-purple-600 to-purple-400 rounded-full transition-all duration-500" style="width: 0%"></div>
                    </div>

                    <div class="flex justify-between text-[11px] text-gray-400">
                        <span id="fast-started-label">Not fasting</span>
                        <span id="fast-remaining-label">Goal: 13h (from 8:00 PM)</span>
                    </div>
                </div>

                <div class="grid grid-cols-2 gap-2.5">
                    <button id="fast-8pm-btn" onclick="startFastAt8PM()" class="py-3 rounded-xl bg-purple-500/20 border border-purple-400/40 text-purple-200 hover:bg-purple-500/30 text-xs font-semibold transition-all active:scale-95">
                        Start at 8:00 PM
                    </button>
                    <button id="fast-now-btn" onclick="toggleFastNow()" class="py-3 rounded-xl bg-surfaceLight border border-borderZen text-gray-200 hover:bg-borderZen text-xs font-semibold transition-all active:scale-95">Start Fast Now</button>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FIXED BOTTOM NAVIGATION BAR ==================== -->
    <nav class="fixed bottom-0 inset-x-0 z-40 bg-obsidian/95 backdrop-blur-md border-t border-borderZen">
        <div class="max-w-xl mx-auto grid grid-cols-4 px-2 py-2 gap-1">
            <button onclick="switchTab('schedule')" data-tab="schedule" class="nav-btn flex flex-col items-center justify-center py-2 rounded-xl transition-all text-gray-400">
                <svg class="w-5 h-5 mb-0.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4"></path>
                </svg>
                <span class="text-[11px] font-medium">Schedule</span>
            </button>
            <button onclick="switchTab('timers')" data-tab="timers" class="nav-btn flex flex-col items-center justify-center py-2 rounded-xl hover:text-gray-200 transition-all text-sage-400 bg-sage-500/10">
                <svg class="w-5 h-5 mb-0.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                </svg>
                <span class="text-[11px] font-medium">Bell &amp; Timer</span>
            </button>
            <button onclick="switchTab('breath')" data-tab="breath" class="nav-btn flex flex-col items-center justify-center py-2 rounded-xl text-gray-400 hover:text-gray-200 transition-all">
                <svg class="w-5 h-5 mb-0.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.828 14.828a4 4 0 01-5.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                </svg>
                <span class="text-[11px] font-medium">Breath</span>
            </button>
            <button onclick="switchTab('rituals')" data-tab="rituals" class="nav-btn flex flex-col items-center justify-center py-2 rounded-xl text-gray-400 hover:text-gray-200 transition-all">
                <svg class="w-5 h-5 mb-0.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"></path>
                </svg>
                <span class="text-[11px] font-medium">Rituals</span>
            </button>
        </div>
    </nav>

    <!-- ==================== FIRST-LAUNCH WELCOME MODAL ==================== -->
    <div id="welcome-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/85 backdrop-blur-sm">
        <div class="w-full max-w-sm rounded-3xl bg-surface border border-sage-400/40 p-6 space-y-5 shadow-2xl">
            <div class="text-center space-y-2">
                <div class="w-12 h-12 mx-auto rounded-2xl bg-sage-500/15 border border-sage-400/40 flex items-center justify-center">
                    <span class="w-4 h-4 rounded-full bg-amberZen-400 shadow-[0_0_12px_rgba(251,191,36,0.7)]"></span>
                </div>
                <span class="text-[10px] font-semibold uppercase tracking-widest text-sage-400 block">Welcome to</span>
                <h2 class="text-2xl font-semibold text-white tracking-tight">Bunker Mode</h2>
                <p class="text-xs text-gray-400 leading-relaxed">
                    A calm, disciplined daily rhythm built around walking meditation, seated stillness, intentional movement, and unhurried presence.
                </p>
            </div>

            <div class="space-y-2.5 text-xs">
                <div class="p-3 rounded-xl bg-obsidian/70 border border-borderZen/70 flex items-start gap-2.5">
                    <span class="text-sage-400 font-bold mt-0.5">1.</span>
                    <p class="text-gray-300"><strong class="text-white">Pick Your Morning Pace:</strong> Choose At Wake (5:00 AM), 1 Hour, 2 Hours, or 4 Hours wake-up windows.</p>
                </div>
                <div class="p-3 rounded-xl bg-obsidian/70 border border-borderZen/70 flex items-start gap-2.5">
                    <span class="text-amberZen-400 font-bold mt-0.5">2.</span>
                    <p class="text-gray-300"><strong class="text-white">Mindfulness Bell + 3 Breaths:</strong> Set 30m in the morning and 15m after coffee to catch the analyzing mind.</p>
                </div>
                <div class="p-3 rounded-xl bg-obsidian/70 border border-borderZen/70 flex items-start gap-2.5">
                    <span class="text-sky-400 font-bold mt-0.5">3.</span>
                    <p class="text-gray-300"><strong class="text-white">100% Private &amp; Offline:</strong> No accounts, no ads, and zero tracking. Everything stays strictly on your phone.</p>
                </div>
            </div>

            <button onclick="dismissWelcomeModal()" class="w-full py-3.5 rounded-xl bg-sage-500 hover:bg-sage-400 text-obsidian font-semibold text-sm transition-all active:scale-95">
                Enter Bunker Mode
            </button>
        </div>
    </div>

    <!-- ==================== MINDFULNESS BELL OVERLAY MODAL ==================== -->
    <div id="bell-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="w-full max-w-sm rounded-3xl bg-surface border border-amberZen-400/40 p-6 text-center space-y-4 shadow-2xl">
            <div class="space-y-1">
                <span class="text-[11px] font-semibold uppercase tracking-widest text-amberZen-400">Mindfulness Bell</span>
                <h3 class="text-xl font-semibold text-white">Pause &amp; Take 3 Slow Breaths</h3>
            </div>

            <!-- Guided 3 Slow Deep Breaths Orb (4s Inhale / 6s Exhale) -->
            <div class="py-2 flex flex-col items-center justify-center">
                <div class="w-36 h-36 rounded-full border border-borderZen/70 bg-obsidian/60 flex items-center justify-center relative">
                    <div id="bell-breath-orb" class="w-20 h-20 rounded-full bg-amberZen-500/20 border-2 border-amberZen-400/70 shadow-[0_0_24px_rgba(251,191,36,0.2)] flex flex-col items-center justify-center" style="transform: scale(0.85);">
                        <span id="bell-breath-phase" class="text-[11px] font-semibold uppercase tracking-widest text-white">Inhale</span>
                        <span id="bell-breath-count" class="text-2xl font-light text-amberZen-300 tabular-nums leading-tight">4</span>
                    </div>
                </div>

                <!-- 3 Breath Progress Dots -->
                <div class="flex items-center justify-center gap-2.5 mt-3">
                    <span id="bell-dot-1" class="w-2.5 h-2.5 rounded-full bg-amberZen-400 border border-amberZen-300 transition-all duration-300"></span>
                    <span id="bell-dot-2" class="w-2.5 h-2.5 rounded-full bg-surfaceLight border border-borderZen transition-all duration-300"></span>
                    <span id="bell-dot-3" class="w-2.5 h-2.5 rounded-full bg-surfaceLight border border-borderZen transition-all duration-300"></span>
                </div>
                <p id="bell-breath-status" class="text-xs text-amberZen-300 font-medium mt-1.5">Breath 1 of 3 — Inhale slowly</p>
            </div>

            <!-- Personal Gatha Anchor -->
            <div class="rounded-2xl bg-obsidian/60 border border-borderZen/70 p-3.5 space-y-1.5">
                <p id="bell-gatha-text" class="text-xs text-gray-200 leading-relaxed">"Easy, it's just wind. It's all a matter of opinion. Maybe it does matter, maybe it doesn't matter, but who cares."</p>
                <p class="text-[11px] text-gray-400">
                    Soften your shoulders and move the spotlight back to your body.
                </p>
            </div>

            <div class="flex items-center gap-2 pt-1">
                <button onclick="startBellThreeBreaths(true)" class="px-3.5 py-3.5 rounded-xl bg-surfaceLight border border-borderZen text-amberZen-300 hover:border-amberZen-400/50 text-xs font-medium transition-all active:scale-95 shrink-0">
                    Restart 3
                </button>
                <button id="bell-done-btn" onclick="closeBellModal()" class="flex-1 py-3.5 rounded-xl bg-amberZen-500 hover:bg-amberZen-400 text-obsidian font-semibold text-sm transition-all active:scale-95">
                    I Am Back in the Moment
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== RESET SCHEDULE CONFIRMATION MODAL ==================== -->
    <div id="reset-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="w-full max-w-xs rounded-3xl bg-surface border border-borderZen p-6 text-center space-y-4 shadow-2xl">
            <div class="space-y-1.5">
                <h3 class="text-base font-semibold text-white">Reset Today's Checklist?</h3>
                <p class="text-xs text-gray-400 leading-relaxed">
                    This clears all completed schedule blocks and stretches for today. Your fasting timer and preferences stay intact.
                </p>
            </div>
            <div class="grid grid-cols-2 gap-2.5 pt-1">
                <button onclick="closeResetModal()" class="py-2.5 rounded-xl bg-surfaceLight border border-borderZen text-gray-300 text-xs font-medium hover:text-white transition-all active:scale-95">
                    Cancel
                </button>
                <button onclick="confirmResetSchedule()" class="py-2.5 rounded-xl bg-sage-500 hover:bg-sage-400 text-obsidian text-xs font-semibold transition-all active:scale-95">
                    Reset Day
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== SETTINGS, PERSONALIZATION & PRIVACY MODAL ==================== -->
    <div id="settings-modal" class="fixed inset-0 z-50 items-center justify-center p-4 bg-black/80 backdrop-blur-sm hidden">
        <div class="w-full max-w-sm rounded-3xl bg-surface border border-borderZen p-5 space-y-4 shadow-2xl max-h-[90vh] overflow-y-auto">
            <div class="flex items-start justify-between gap-2">
                <div>
                    <span class="text-[10px] font-semibold uppercase tracking-widest text-sage-400">Personalize &amp; Info</span>
                    <h3 class="text-lg font-semibold text-white mt-0.5">Bunker Mode Settings</h3>
                </div>
                <button onclick="closeSettingsModal()" class="p-1.5 rounded-xl bg-surfaceLight text-gray-400 hover:text-white" aria-label="Close">
                    <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"></path>
                    </svg>
                </button>
            </div>

            <!-- Editable Gatha Anchor -->
            <div class="space-y-1.5">
                <label for="settings-gatha-input" class="text-xs font-medium text-gray-300 block">Personal Gatha Anchor</label>
                <textarea id="settings-gatha-input" rows="3" maxlength="240" class="w-full rounded-xl bg-obsidian border border-borderZen p-3 text-xs text-white leading-relaxed focus:outline-none focus:border-sage-400"></textarea>
            </div>

            <!-- Editable Evening Family / Loved Ones Label -->
            <div class="space-y-1.5">
                <label for="settings-family-input" class="text-xs font-medium text-gray-300 block">Evening Time Label (e.g., family, loved ones, daughters)</label>
                <input id="settings-family-input" type="text" maxlength="60" placeholder="your daughters &amp; family" class="w-full rounded-xl bg-obsidian border border-borderZen px-3 py-2.5 text-xs text-white focus:outline-none focus:border-sage-400">
            </div>

            <div class="grid grid-cols-2 gap-2">
                <button onclick="restoreDefaultPreferences()" class="py-2.5 rounded-xl bg-surfaceLight border border-borderZen text-gray-300 hover:text-white text-xs font-medium transition-all active:scale-95">
                    Restore Defaults
                </button>
                <button onclick="saveUserPreferences()" class="py-2.5 rounded-xl bg-sage-500 hover:bg-sage-400 text-obsidian text-xs font-semibold transition-all active:scale-95">
                    Save Changes
                </button>
            </div>

            <!-- Install on Phone / Home Screen Panel -->
            <div id="settings-install-card" class="rounded-2xl bg-obsidian/70 border border-sage-400/30 p-3.5 space-y-2.5">
                <div class="flex items-center justify-between gap-2">
                    <span class="text-xs font-semibold text-sage-300">Install on Phone</span>
                    <span id="settings-install-badge" class="text-[10px] font-semibold px-2 py-0.5 rounded-full bg-surfaceLight text-gray-300 border border-borderZen">Preview Mode</span>
                </div>
                <p id="settings-install-status" class="text-[11px] text-gray-300 leading-relaxed">Copy or download index.html below, host it on HTTPS (GitHub Pages or tiiny.host), and open it in Chrome to install.</p>
                <button id="settings-native-install-btn" onclick="triggerNativeInstall()" class="hidden w-full py-2.5 rounded-xl bg-sage-500 hover:bg-sage-400 text-obsidian text-xs font-semibold transition-all active:scale-95">
                    Install App to Home Screen
                </button>
                <div id="settings-local-file-tools" class="space-y-2 pt-1">
                    <p class="text-[11px] text-amberZen-300 leading-relaxed">
                        Chrome blocks "Add to Home screen" on local <strong>content://</strong> files. Upload <strong>index.html</strong> to a free <strong>https://</strong> link (GitHub Pages or tiiny.host), open that link in Chrome, and the 1-tap Install button unlocks automatically.
                    </p>
                    <div class="grid grid-cols-2 gap-2">
                        <button onclick="copyAppCode()" class="py-2 px-2 rounded-xl bg-surfaceLight border border-borderZen text-sage-300 hover:border-sage-400/50 text-[11px] font-semibold transition-all active:scale-95">
                            Copy index.html
                        </button>
                        <button onclick="downloadAppFile()" class="py-2 px-2 rounded-xl bg-surfaceLight border border-borderZen text-gray-200 hover:border-sage-400/50 text-[11px] font-medium transition-all active:scale-95">
                            Download File
                        </button>
                    </div>
                </div>
            </div>

            <!-- Collapsible Privacy Policy (Required for Google Play Store) -->
            <div class="rounded-2xl bg-obsidian/70 border border-borderZen overflow-hidden">
                <button onclick="toggleAccordion('privacy-policy-panel', 'privacy-chevron')" class="w-full px-3.5 py-3 flex items-center justify-between text-left hover:bg-surfaceLight/40 transition-colors">
                    <span class="text-xs font-semibold text-gray-200">Privacy Policy &amp; Data Safety</span>
                    <svg id="privacy-chevron" class="w-4 h-4 text-gray-400 transition-transform duration-200" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"></path>
                    </svg>
                </button>
                <div id="privacy-policy-panel" class="hidden px-3.5 pb-3.5 pt-1 border-t border-borderZen/60 space-y-2 text-[11px] text-gray-400 leading-relaxed">
                    <p><strong class="text-gray-200">Zero Data Collection:</strong> Bunker Mode does not collect, transmit, sell, or share any personal information, analytics, location data, or usage telemetry.</p>
                    <p><strong class="text-gray-200">On-Device Storage Only:</strong> Your daily checkmarks, timers, water count, sipping log, fasting clock, and custom gatha are saved exclusively on your own device via local browser storage.</p>
                    <p><strong class="text-gray-200">No Accounts &amp; No Ads:</strong> This app works completely offline once loaded and contains zero third-party ad networks or tracking SDKs.</p>
                </div>
            </div>

            <!-- App Version & Re-open Guide -->
            <div class="flex items-center justify-between pt-1 text-[11px] text-gray-500">
                <span>Bunker Mode v1.0 • Play Store Edition</span>
                <button onclick="closeSettingsModal(); openWelcomeModal();" class="text-sage-400 hover:text-sage-300 font-medium">View Guide</button>
            </div>
        </div>
    </div>

    <!-- ==================== ADD TO CALENDAR MODAL ==================== -->
    <div id="calendar-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="w-full max-w-sm rounded-3xl bg-surface border border-sky-400/35 p-5 space-y-4 shadow-2xl max-h-[90vh] overflow-y-auto">
            <div class="flex items-start justify-between gap-2">
                <div>
                    <span class="text-[10px] font-semibold uppercase tracking-widest text-sky-400">Calendar Sync</span>
                    <h3 class="text-lg font-semibold text-white mt-0.5">Add Bunker Mode to Calendar</h3>
                    <p id="calendar-pace-summary" class="text-xs text-gray-400 mt-0.5">Synced to 2 Hours Wake-Up (4:00 AM)</p>
                </div>
                <button onclick="closeCalendarModal()" class="p-1.5 rounded-xl bg-surfaceLight text-gray-400 hover:text-white" aria-label="Close">
                    <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"></path>
                    </svg>
                </button>
            </div>

            <!-- Option 1: All-in-One .ics Import -->
            <div class="p-3.5 rounded-2xl bg-obsidian/70 border border-borderZen space-y-2.5">
                <div>
                    <p class="text-xs font-semibold text-white">All Blocks at Once (.ics Calendar File)</p>
                    <p class="text-[11px] text-gray-400 mt-0.5">Imports your full Mon–Sat schedule + Sunday Total Rest Day in one step into Google or Samsung Calendar.</p>
                </div>
                <div class="grid grid-cols-2 gap-2">
                    <button onclick="downloadCalendarICS()" class="py-2.5 px-2 rounded-xl bg-sky-500 hover:bg-sky-400 text-obsidian font-semibold text-xs transition-all active:scale-95">
                        Download .ics
                    </button>
                    <button onclick="copyCalendarICS()" class="py-2.5 px-2 rounded-xl bg-surfaceLight border border-borderZen text-sky-300 hover:border-sky-400/50 font-semibold text-xs transition-all active:scale-95">
                        Copy .ics Text
                    </button>
                </div>
            </div>

            <!-- Option 2: 1-Tap Google Calendar Links -->
            <div class="space-y-2">
                <div class="flex items-center justify-between px-0.5">
                    <span class="text-[11px] font-semibold uppercase tracking-wider text-sage-400">Or Tap Each Block for Google Calendar</span>
                </div>
                <div id="calendar-events-list" class="space-y-2">
                    <!-- Populated dynamically based on selected Morning Pace -->
                </div>
            </div>

            <button onclick="closeCalendarModal()" class="w-full py-2.5 rounded-xl bg-surfaceLight border border-borderZen text-gray-300 text-xs font-medium">
                Done
            </button>
        </div>
    </div>

    <!-- ==================== TOAST NOTIFICATION ==================== -->
    <div id="toast" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 transition-all duration-300">
        <div id="toast-inner" class="px-4 py-2.5 rounded-full bg-surfaceLight border border-sage-400/50 text-sage-300 text-xs font-medium shadow-xl whitespace-nowrap">
            Notification
        </div>
    </div>

    <!-- ==================== APPLICATION LOGIC ==================== -->
    <script>
        /* =====================================================================
           1. DEFAULTS, STRETCHES & SCHEDULE BLUEPRINT
           ===================================================================== */
        const DEFAULT_GATHA = "Easy, it's just wind. It's all a matter of opinion. Maybe it does matter, maybe it doesn't matter, but who cares.";
        const DEFAULT_FAMILY_LABEL = "family & loved ones";

        const STRETCHES = [
            "1. Standing Back Extension",
            "2. Overhead Reach & Side Bend",
            "3. Chest & Shoulder Opener",
            "4. Abdominal Stretch",
            "5. Lying Single Knee-to-Chest",
            "6. Lying Double Knee-to-Chest",
            "7. Happy Baby",
            "8. Seated Single-Leg Hamstring Stretch",
            "9. Butterfly Stretch",
            "10. Standing Forward Fold → Quad & Calf Stretch",
            "Joint Movements: Rotation 2–3 each way, each joint"
        ];

        function getScheduleSections() {
            const familyLabel = state.familyLabel || DEFAULT_FAMILY_LABEL;
            return [
                {
                    id: 'waking',
                    title: 'Waking Up',
                    subtitle: 'Unhurried ramp into presence & morning training',
                    accent: 'text-sage-400',
                    items: [
                        {
                            id: 'w1',
                            title: 'Wake Up (No Snooze) → Floor Sit & Slow Walk',
                            detail: 'Meditate for 5–10 minutes on the floor, then slow walking meditation outside for 5 minutes.',
                            action: { type: 'timer', minutes: 10, label: 'Floor Sit (10m)' }
                        },
                        {
                            id: 'w2',
                            title: 'Wake-Up Window, Just Sitting & Cool Water',
                            detail: 'Let self wake up before continuing (1–4 hours based on your selected Morning Pace). Sit on bed or chair ("just sitting") and hydrate with cool tap water (16–32 oz).',
                            action: { type: 'tab', tab: 'rituals', label: 'Track Water' }
                        },
                        {
                            id: 'w3',
                            title: 'Energizing Breathwork & PT Staging',
                            detail: 'Perform 3–5 minutes of waking energizing breathing exercise to clear grogginess. Wash face/head, brush teeth, dress in PT gear, stage your water, pack, or timer for morning training, and get present.',
                            action: { type: 'breath', mode: 'energize', duration: 5, label: 'Wake-Up Breath' }
                        },
                        {
                            id: 'w4',
                            title: '4-Minute Peaceful Warrior Workout',
                            detail: 'Get present and complete the 4-minute Peaceful Warrior Workout.',
                            action: { type: 'timer', minutes: 4, label: '4m Timer' }
                        },
                        {
                            id: 'w5',
                            title: '10-Step Stretches & Joint Rotations',
                            detail: 'Complete stretches 1–10 in order, then joint movements (rotation 2–3 each way, each joint).',
                            hasStretches: true
                        },
                        {
                            id: 'w6',
                            title: 'Siu Lim Tao',
                            detail: 'Slow, rooted Siu Lim Tao form practice while the body is warm and joints are open.',
                            action: { type: 'timer', minutes: 10, label: '10m Form' }
                        },
                        {
                            id: 'w7',
                            title: 'Meditation (20–30 Min) + Slow Walking Meditation',
                            detail: 'Meditation for 20–30 minutes (softening tension and dropping into transparency), followed by slow walking meditation.',
                            action: { type: 'timer', minutes: 25, label: '25m Sit' }
                        },
                        {
                            id: 'w8',
                            title: 'Enjoy 1/2 Cup of Tea or Coffee (1/2 Hr After Meals)',
                            detail: 'Enjoy 1/2 hour after meals. Half cup only, sipping slowly for 1 hour like Thich Nhat Hanh. Switch your Mindfulness Bell to 15-minute intervals for the rest of the day.',
                            action: { type: 'tab', tab: 'rituals', label: '1h Sip Timer' }
                        },
                        {
                            id: 'w9',
                            title: '5–10 Min Walking & Nasal Down-Regulation Breathing',
                            detail: '5–10 minutes of walking with calm nasal down-regulation breathing.',
                            action: { type: 'timer', minutes: 10, label: '10m Walk' }
                        },
                        {
                            id: 'w10',
                            title: 'Police Call & Inspection (15–20 Min)',
                            detail: '15–20 minutes of strict environment discipline: make your rack (bed), square away gear, clear dishes, and reset your living space.',
                            action: { type: 'timer', minutes: 15, label: '15m Police Call' }
                        },
                        {
                            id: 'w11',
                            title: 'Nature Walk / Fresh Air & Daily Business',
                            detail: 'Step outside for a short walk or fresh air if your body wants to move, do some slow walking meditation in nature, and take care of daily business.',
                            action: { type: 'timer', minutes: 10, label: '10m Nature Walk' }
                        }
                    ]
                },
                {
                    id: 'midday',
                    title: 'Midday',
                    subtitle: 'Nourish, deep relaxation & spaced sipping',
                    accent: 'text-amberZen-400',
                    items: [
                        {
                            id: 'm1',
                            title: 'Eat Lunch When Hungry',
                            detail: 'Eat lunch when you are hungry — mindful and unhurried.'
                        },
                        {
                            id: 'm2',
                            title: 'Deep Relaxation (60 Minutes)',
                            detail: 'Deep relaxation for 60 minutes, then take care of daily business.',
                            action: { type: 'timer', minutes: 60, label: '60m Deep Rest' }
                        },
                        {
                            id: 'm3',
                            title: 'Enjoy 1/2 Cup Warm Tea or Coffee (1 Hr After Meals)',
                            detail: 'Enjoy 1/2 cup warm tea or coffee 1 hour after meals. Space 2–3 hours from your last cup and sip slowly for 1 hour like Thich Nhat Hanh.',
                            action: { type: 'tab', tab: 'rituals', label: 'Check Spacing' }
                        },
                        {
                            id: 'm4',
                            title: 'Take Care of Daily Business',
                            detail: 'Take care of daily business with steady, unhurried focus.'
                        }
                    ]
                },
                {
                    id: 'evening',
                    title: 'Evening',
                    subtitle: 'Dinner, fasting, breathwork, study & wind-down',
                    accent: 'text-purple-400',
                    items: [
                        {
                            id: 'e1',
                            title: 'Family Dinner & Intermittent Fasting (8:00 PM)',
                            detail: 'Family dinner, then start intermittent fasting after dinner. Go to bed lightly hungry (start at 8:00 PM — 13 hour or 16 hour fast).',
                            action: { type: 'tab', tab: 'rituals', label: 'Fast Tracker' }
                        },
                        {
                            id: 'e2',
                            title: 'Evening Wind-Down Breathing (5–10 Min)',
                            detail: 'Use breathing exercise 4/6, 6/9, or 10/15 for 5–10 minutes to settle the nervous system.',
                            action: { type: 'breath', mode: '4-6', duration: 5, label: '4/6 Breathing' }
                        },
                        {
                            id: 'e3',
                            title: 'Dharma Talk / Study Time',
                            detail: 'Study time: listen to a dharma talk or study from Thich Nhat Hanh or other mindful teachings.',
                            action: { type: 'timer', minutes: 20, label: '20m Study' }
                        },
                        {
                            id: 'e4',
                            title: `Relax with ${familyLabel} & Wind Down`,
                            detail: `Relax, spend unhurried time with ${familyLabel}, and wind down for restful sleep.`
                        }
                    ]
                }
            ];
        }

        /* =====================================================================
           2. BREATHWORK MODES & MORNING PACE PRESETS
           ===================================================================== */
        const BREATH_MODES = {
            '4-6': {
                inhale: 4,
                exhale: 6,
                note: 'Inhale gently through the nose for 4s, exhale slowly for 6s.'
            },
            '6-9': {
                inhale: 6,
                exhale: 9,
                note: 'Deep calm rhythm: inhale softly for 6s, long unhurried exhale for 9s.'
            },
            '10-15': {
                inhale: 10,
                exhale: 15,
                note: 'Extended wind-down: slow 10s nasal inhale, deeply softening 15s exhale.'
            },
            'energize': {
                inhale: 2,
                exhale: 2,
                note: 'Morning wake-up rhythm: crisp 2s inhale, brisk 2s exhale to clear grogginess.'
            }
        };

        const MORNING_PRESETS = {
            '0h': {
                key: '0h',
                label: 'At Wake Up',
                wakeTime: '5:00 AM',
                windowLabel: 'Jump straight into routine',
                wakeMinutes: 0,
                routineLabel: '2 hrs 30 min routine',
                coffeeTime: '7:30 AM',
                w2Tag: 'At Wake Up • Jump right into routine'
            },
            '1h': {
                key: '1h',
                label: '1 Hour Wake-Up',
                wakeTime: '5:00 AM',
                windowLabel: '1 hour wake-up',
                wakeMinutes: 60,
                routineLabel: '2 hrs 30 min routine',
                coffeeTime: '8:30 AM',
                w2Tag: '1 Hour Wake-Up (5:00 AM)'
            },
            '2h': {
                key: '2h',
                label: '2 Hours Wake-Up',
                wakeTime: '4:00 AM',
                windowLabel: '2 hours wake-up',
                wakeMinutes: 120,
                routineLabel: '2 hrs 30 min routine',
                coffeeTime: '9:00 AM',
                w2Tag: '2 Hours Wake-Up (4:00 AM)'
            },
            '4h': {
                key: '4h',
                label: '4 Hours Wake-Up',
                wakeTime: '4:00 AM',
                windowLabel: '4 hours wake-up',
                wakeMinutes: 240,
                routineLabel: '2 hrs 30 min routine',
                coffeeTime: '11:00 AM',
                w2Tag: '4 Hours Wake-Up (4:00 AM)'
            }
        };

        /* =====================================================================
           3. STATE MANAGEMENT & LOCAL STORAGE PERSISTENCE
           ===================================================================== */
        const STORAGE_KEY = 'bunker_mode_playstore_v1';
        const RING_CIRCUMFERENCE = 326.73;

        const state = {
            dateKey: getTodayDateKey(),
            hasSeenWelcome: false,
            activeTab: 'schedule',
            morningPreset: '2h',
            gathaText: DEFAULT_GATHA,
            familyLabel: DEFAULT_FAMILY_LABEL,
            soundEnabled: true,
            sundayMode: new Date().getDay() === 0,
            sundayPeek: false,
            stretchesOpen: false,
            completedTasks: new Set(),
            completedStretches: new Set(),
            waterOz: 0,
            wakeLockDesired: false,
            bell: {
                intervalMin: 15,
                remainingSec: 15 * 60,
                running: false,
                endAt: null
            },
            practice: {
                totalSec: 20 * 60,
                remainingSec: 20 * 60,
                label: 'Seated Meditation',
                running: false,
                endAt: null
            },
            breath: {
                mode: '4-6',
                durationMin: 5,
                remainingSec: 5 * 60,
                running: false,
                phase: 'ready',
                phaseSecLeft: 0
            },
            sip: {
                totalSec: 60 * 60,
                remainingSec: 60 * 60,
                running: false,
                endAt: null,
                cupsToday: 0,
                lastCupFinishedAt: null
            },
            fast: {
                goalHours: 13,
                startedAt: null
            }
        };

        // Runtime handles
        let masterTickInterval = null;
        let breathTickInterval = null;
        let bellBreathInterval = null;
        let toastTimer = null;
        let wakeLockSentinel = null;
        let deferredInstallPrompt = null;
        let installBannerDismissed = false;
        let bowlSynth = null;
        let chimeSynth = null;

        function getTodayDateKey() {
            const d = new Date();
            const y = d.getFullYear();
            const m = String(d.getMonth() + 1).padStart(2, '0');
            const day = String(d.getDate()).padStart(2, '0');
            return `${y}-${m}-${day}`;
        }

        function saveState() {
            try {
                const payload = {
                    dateKey: state.dateKey,
                    hasSeenWelcome: state.hasSeenWelcome,
                    activeTab: state.activeTab,
                    morningPreset: state.morningPreset,
                    gathaText: state.gathaText,
                    familyLabel: state.familyLabel,
                    soundEnabled: state.soundEnabled,
                    sundayMode: state.sundayMode,
                    completedTasks: Array.from(state.completedTasks),
                    completedStretches: Array.from(state.completedStretches),
                    waterOz: state.waterOz,
                    wakeLockDesired: state.wakeLockDesired,
                    bell: state.bell,
                    practice: state.practice,
                    breath: {
                        mode: state.breath.mode,
                        durationMin: state.breath.durationMin
                    },
                    sip: state.sip,
                    fast: state.fast
                };
                localStorage.setItem(STORAGE_KEY, JSON.stringify(payload));
            } catch (e) {
                // Local storage unavailable in restricted private modes
            }
        }

        function loadState() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (!raw) return;
                const saved = JSON.parse(raw);
                const today = getTodayDateKey();
                const isNewDay = saved.dateKey !== today;

                state.dateKey = today;
                if (typeof saved.hasSeenWelcome === 'boolean') state.hasSeenWelcome = saved.hasSeenWelcome;
                if (typeof saved.soundEnabled === 'boolean') state.soundEnabled = saved.soundEnabled;
                if (typeof saved.wakeLockDesired === 'boolean') state.wakeLockDesired = saved.wakeLockDesired;
                if (typeof saved.gathaText === 'string' && saved.gathaText.trim()) state.gathaText = saved.gathaText.trim();
                if (typeof saved.familyLabel === 'string' && saved.familyLabel.trim()) state.familyLabel = saved.familyLabel.trim();
                if (saved.morningPreset && MORNING_PRESETS[saved.morningPreset]) {
                    state.morningPreset = saved.morningPreset;
                }
                if (saved.activeTab && ['schedule', 'timers', 'breath', 'rituals'].includes(saved.activeTab)) {
                    state.activeTab = saved.activeTab;
                }

                // Daily checkboxes & water reset automatically each new day
                if (!isNewDay) {
                    if (typeof saved.sundayMode === 'boolean') state.sundayMode = saved.sundayMode;
                    if (Array.isArray(saved.completedTasks)) state.completedTasks = new Set(saved.completedTasks);
                    if (Array.isArray(saved.completedStretches)) state.completedStretches = new Set(saved.completedStretches);
                    if (typeof saved.waterOz === 'number') state.waterOz = Math.max(0, Math.min(64, saved.waterOz));
                } else {
                    state.sundayMode = new Date().getDay() === 0;
                    state.completedTasks = new Set();
                    state.completedStretches = new Set();
                    state.waterOz = 0;
                }

                // Reload-proof Mindfulness Bell
                if (saved.bell) {
                    state.bell.intervalMin = Number(saved.bell.intervalMin) || 15;
                    state.bell.running = Boolean(saved.bell.running);
                    state.bell.endAt = saved.bell.endAt ? Number(saved.bell.endAt) : null;
                    state.bell.remainingSec = Number(saved.bell.remainingSec) || (state.bell.intervalMin * 60);

                    if (state.bell.running && state.bell.endAt) {
                        const diffSec = Math.ceil((state.bell.endAt - Date.now()) / 1000);
                        if (diffSec > 0) {
                            state.bell.remainingSec = diffSec;
                        } else {
                            const intervalMs = state.bell.intervalMin * 60000;
                            const overdueMs = Date.now() - state.bell.endAt;
                            const remMs = intervalMs - (overdueMs % intervalMs);
                            state.bell.endAt = Date.now() + remMs;
                            state.bell.remainingSec = Math.ceil(remMs / 1000);
                        }
                    }
                }

                // Reload-proof Practice Timer
                if (saved.practice) {
                    state.practice.totalSec = Number(saved.practice.totalSec) || 1200;
                    state.practice.label = saved.practice.label || 'Seated Meditation';
                    state.practice.running = Boolean(saved.practice.running);
                    state.practice.endAt = saved.practice.endAt ? Number(saved.practice.endAt) : null;
                    state.practice.remainingSec = Number(saved.practice.remainingSec) || state.practice.totalSec;

                    if (state.practice.running && state.practice.endAt) {
                        const diffSec = Math.ceil((state.practice.endAt - Date.now()) / 1000);
                        if (diffSec > 0) {
                            state.practice.remainingSec = diffSec;
                        } else {
                            state.practice.running = false;
                            state.practice.endAt = null;
                            state.practice.remainingSec = 0;
                        }
                    }
                }

                // Breathwork defaults
                if (saved.breath) {
                    if (BREATH_MODES[saved.breath.mode]) state.breath.mode = saved.breath.mode;
                    if ([3, 5, 10].includes(Number(saved.breath.durationMin))) {
                        state.breath.durationMin = Number(saved.breath.durationMin);
                        state.breath.remainingSec = state.breath.durationMin * 60;
                    }
                }

                // Reload-proof 1-Hour Slow Sipping & Spacing
                if (saved.sip) {
                    state.sip.cupsToday = isNewDay ? 0 : (Number(saved.sip.cupsToday) || 0);
                    if (saved.sip.lastCupFinishedAt && (Date.now() - Number(saved.sip.lastCupFinishedAt) < 6 * 3600000)) {
                        state.sip.lastCupFinishedAt = Number(saved.sip.lastCupFinishedAt);
                    } else if (!isNewDay && saved.sip.lastCupFinishedAt) {
                        state.sip.lastCupFinishedAt = Number(saved.sip.lastCupFinishedAt);
                    }
                    state.sip.running = Boolean(saved.sip.running);
                    state.sip.endAt = saved.sip.endAt ? Number(saved.sip.endAt) : null;
                    state.sip.remainingSec = Number(saved.sip.remainingSec) || 3600;
                    if (state.sip.running && state.sip.endAt) {
                        const diffSec = Math.ceil((state.sip.endAt - Date.now()) / 1000);
                        if (diffSec > 0) {
                            state.sip.remainingSec = diffSec;
                        } else {
                            state.sip.running = false;
                            state.sip.endAt = null;
                            state.sip.remainingSec = 3600;
                        }
                    }
                }

                // Intermittent Fasting (persists across midnight)
                if (saved.fast) {
                    state.fast.goalHours = Number(saved.fast.goalHours) === 16 ? 16 : 13;
                    state.fast.startedAt = saved.fast.startedAt ? Number(saved.fast.startedAt) : null;
                }
            } catch (e) {
                // Ignore corrupted storage
            }
        }

        /* =====================================================================
           4. AUDIO ENGINE (Synthesized Tibetan Singing Bowl & Gentle Chime)
           ===================================================================== */
        async function ensureAudioUnlocked() {
            if (!state.soundEnabled) return false;
            try {
                if (typeof Tone !== 'undefined') {
                    if (Tone.context.state !== 'running') {
                        await Tone.start();
                    }
                    if (!bowlSynth) {
                        bowlSynth = new Tone.PolySynth(Tone.Synth, {
                            oscillator: { type: 'sine' },
                            envelope: {
                                attack: 0.03,
                                decay: 3.4,
                                sustain: 0.08,
                                release: 2.8
                            }
                        }).toDestination();
                        bowlSynth.volume.value = -10;
                    }
                    if (!chimeSynth) {
                        chimeSynth = new Tone.Synth({
                            oscillator: { type: 'sine' },
                            envelope: {
                                attack: 0.02,
                                decay: 0.9,
                                sustain: 0.02,
                                release: 0.8
                            }
                        }).toDestination();
                        chimeSynth.volume.value = -16;
                    }
                    return true;
                }
            } catch (e) {}
            return false;
        }

        async function playSingingBowl() {
            try {
                if (navigator.vibrate) navigator.vibrate([120, 80, 180]);
            } catch (e) {}

            if (!state.soundEnabled) return;
            const ok = await ensureAudioUnlocked();
            if (ok && bowlSynth) {
                try {
                    bowlSynth.triggerAttackRelease(['D4', 'A4', 'E5'], 2.4, Tone.now());
                } catch (e) {}
            }
        }

        async function playSoftChime(note = 'A4') {
            if (!state.soundEnabled) return;
            const ok = await ensureAudioUnlocked();
            if (ok && chimeSynth) {
                try {
                    chimeSynth.triggerAttackRelease(note, 0.35);
                } catch (e) {}
            }
        }

        function toggleSound() {
            state.soundEnabled = !state.soundEnabled;
            updateSoundUI();
            saveState();
            if (state.soundEnabled) {
                playSoftChime('E5');
                showToast('Sound On');
            } else {
                showToast('Sound Muted');
            }
        }

        function updateSoundUI() {
            const onIcon = document.getElementById('sound-on-icon');
            const offIcon = document.getElementById('sound-off-icon');
            if (!onIcon || !offIcon) return;
            onIcon.classList.toggle('hidden', !state.soundEnabled);
            offIcon.classList.toggle('hidden', state.soundEnabled);
        }

        /* =====================================================================
           5. KEEP SCREEN AWAKE (Screen Wake Lock API)
           ===================================================================== */
        async function requestWakeLock() {
            if (!('wakeLock' in navigator)) {
                updateWakeLockUI(false, 'Not supported in this browser');
                return false;
            }
            try {
                wakeLockSentinel = await navigator.wakeLock.request('screen');
                wakeLockSentinel.addEventListener('release', () => {
                    wakeLockSentinel = null;
                    updateWakeLockUI(
                        state.wakeLockDesired,
                        state.wakeLockDesired ? 'Tap screen to re-arm awake lock' : 'Helps the bell ring on time while open'
                    );
                });
                updateWakeLockUI(true, 'Screen staying awake for your bell');
                return true;
            } catch (e) {
                updateWakeLockUI(state.wakeLockDesired, 'Tap again if blocked by battery saver');
                return false;
            }
        }

        async function releaseWakeLock() {
            if (wakeLockSentinel) {
                try {
                    await wakeLockSentinel.release();
                } catch (e) {}
                wakeLockSentinel = null;
            }
            updateWakeLockUI(false, 'Helps the bell ring on time while open');
        }

        async function toggleWakeLock() {
            state.wakeLockDesired = !state.wakeLockDesired;
            saveState();
            if (state.wakeLockDesired) {
                const ok = await requestWakeLock();
                showToast(ok ? 'Keep Screen Awake: ON' : 'Keep Screen Awake enabled');
            } else {
                await releaseWakeLock();
                showToast('Keep Screen Awake: OFF');
            }
        }

        function updateWakeLockUI(active, subtext) {
            const btn = document.getElementById('wakelock-toggle');
            const knob = document.getElementById('wakelock-knob');
            const sub = document.getElementById('wakelock-subtext');
            if (!btn || !knob) return;
            btn.setAttribute('aria-checked', String(active));
            btn.classList.toggle('bg-sage-500/40', active);
            btn.classList.toggle('bg-surfaceLight', !active);
            knob.classList.toggle('translate-x-5', active);
            knob.classList.toggle('translate-x-0', !active);
            knob.classList.toggle('bg-sage-300', active);
            knob.classList.toggle('bg-gray-400', !active);
            if (sub && subtext) sub.textContent = subtext;
        }

        /* =====================================================================
           6. UTILITIES, NAVIGATION, WELCOME & SETTINGS PERSONALIZATION
           ===================================================================== */
        function escapeHTML(str) {
            return String(str).replace(/[&<>"']/g, (ch) => ({
                '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
            }[ch]));
        }

        function formatMMSS(totalSec) {
            const safe = Math.max(0, Math.floor(totalSec));
            const m = Math.floor(safe / 60);
            const s = safe % 60;
            return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`;
        }

        function formatClockDuration(totalSec) {
            const safe = Math.max(0, Math.floor(totalSec));
            const h = Math.floor(safe / 3600);
            const m = Math.floor((safe % 3600) / 60);
            const s = safe % 60;
            if (h > 0) {
                return `${h}:${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`;
            }
            return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`;
        }

        function formatHHMMSS(totalSec) {
            const safe = Math.max(0, Math.floor(totalSec));
            const h = Math.floor(safe / 3600);
            const m = Math.floor((safe % 3600) / 60);
            const s = safe % 60;
            return `${String(h).padStart(2, '0')}:${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`;
        }

        function formatClockTime(ts) {
            return new Date(ts).toLocaleTimeString([], { hour: 'numeric', minute: '2-digit' });
        }

        function updateHeaderDate() {
            const el = document.getElementById('header-date');
            if (!el) return;
            el.textContent = new Date().toLocaleDateString([], {
                weekday: 'long',
                month: 'short',
                day: 'numeric'
            });
        }

        function switchTab(tabName) {
            state.activeTab = tabName;
            ['schedule', 'timers', 'breath', 'rituals'].forEach((t) => {
                const sec = document.getElementById(`tab-${t}`);
                if (sec) sec.classList.toggle('hidden', t !== tabName);
            });

            document.querySelectorAll('.nav-btn').forEach((btn) => {
                const isActive = btn.getAttribute('data-tab') === tabName;
                btn.classList.toggle('text-sage-400', isActive);
                btn.classList.toggle('bg-sage-500/10', isActive);
                btn.classList.toggle('text-gray-400', !isActive);
            });

            window.scrollTo({ top: 0, behavior: 'smooth' });
            saveState();
        }

        function toggleAccordion(bodyId, chevronId) {
            const body = document.getElementById(bodyId);
            const chevron = document.getElementById(chevronId);
            if (!body) return;
            const isHidden = body.classList.toggle('hidden');
            if (chevron) chevron.classList.toggle('rotate-180', !isHidden);
        }

        function showToast(msg) {
            const toast = document.getElementById('toast');
            const inner = document.getElementById('toast-inner');
            if (!toast || !inner) return;
            inner.textContent = msg;
            toast.classList.remove('opacity-0', '-translate-y-1');
            toast.classList.add('opacity-100', 'translate-y-0');
            if (toastTimer) clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.add('opacity-0');
                toast.classList.remove('opacity-100');
            }, 2400);
        }

        function openWelcomeModal() {
            const m = document.getElementById('welcome-modal');
            if (m) {
                m.classList.remove('hidden');
                m.classList.add('flex');
            }
        }

        function dismissWelcomeModal() {
            state.hasSeenWelcome = true;
            saveState();
            const m = document.getElementById('welcome-modal');
            if (m) {
                m.classList.add('hidden');
                m.classList.remove('flex');
            }
            ensureAudioUnlocked();
        }

        function openSettingsModal() {
            const gathaInput = document.getElementById('settings-gatha-input');
            const familyInput = document.getElementById('settings-family-input');
            if (gathaInput) gathaInput.value = state.gathaText;
            if (familyInput) familyInput.value = state.familyLabel;
            updateInstallUI();
            const m = document.getElementById('settings-modal');
            if (m) {
                m.classList.remove('hidden');
                m.classList.add('flex');
            }
        }

        function closeSettingsModal() {
            const m = document.getElementById('settings-modal');
            if (m) {
                m.classList.add('hidden');
                m.classList.remove('flex');
            }
        }

        function updatePersonalizationUI() {
            const gathaDisplay = document.getElementById('gatha-display-text');
            const bellGatha = document.getElementById('bell-gatha-text');
            const quoted = `"${state.gathaText}"`;
            if (gathaDisplay) gathaDisplay.textContent = quoted;
            if (bellGatha) bellGatha.textContent = quoted;
        }

        function saveUserPreferences() {
            const gathaInput = document.getElementById('settings-gatha-input');
            const familyInput = document.getElementById('settings-family-input');
            if (gathaInput && gathaInput.value.trim()) {
                state.gathaText = gathaInput.value.trim();
            }
            if (familyInput && familyInput.value.trim()) {
                state.familyLabel = familyInput.value.trim();
            }
            saveState();
            updatePersonalizationUI();
            renderSchedule();
            closeSettingsModal();
            showToast('Preferences saved');
        }

        function restoreDefaultPreferences() {
            state.gathaText = DEFAULT_GATHA;
            state.familyLabel = DEFAULT_FAMILY_LABEL;
            const gathaInput = document.getElementById('settings-gatha-input');
            const familyInput = document.getElementById('settings-family-input');
            if (gathaInput) gathaInput.value = state.gathaText;
            if (familyInput) familyInput.value = state.familyLabel;
            saveState();
            updatePersonalizationUI();
            renderSchedule();
            showToast('Default anchor & labels restored');
        }

        /* =====================================================================
           7. SCHEDULE RENDERING, MORNING PACE, STRETCHES & AT-A-GLANCE CARD
           ===================================================================== */
        function selectMorningPreset(presetKey) {
            if (!MORNING_PRESETS[presetKey]) return;
            state.morningPreset = presetKey;
            saveState();
            updateMorningPaceUI();
            renderSchedule();
            const p = MORNING_PRESETS[presetKey];
            showToast(`${p.label}: Wake ${p.wakeTime} • Coffee ${p.coffeeTime}`);
        }

        function updateMorningPaceUI() {
            const p = MORNING_PRESETS[state.morningPreset] || MORNING_PRESETS['2h'];
            const pillEl = document.getElementById('morning-pace-coffee-pill');
            const wakeEl = document.getElementById('morning-pace-wake');
            const winEl = document.getElementById('morning-pace-window');
            const routineEl = document.getElementById('morning-pace-routine');
            const coffeeEl = document.getElementById('morning-pace-coffee');
            const winBtn = document.getElementById('morning-pace-window-btn');

            if (pillEl) pillEl.textContent = `Coffee ${p.coffeeTime}`;
            if (wakeEl) wakeEl.textContent = p.wakeTime;
            if (winEl) winEl.textContent = p.windowLabel;
            if (routineEl) routineEl.textContent = p.routineLabel;
            if (coffeeEl) coffeeEl.textContent = p.coffeeTime;

            if (winBtn) {
                if (p.wakeMinutes > 0) {
                    const hrs = p.wakeMinutes / 60;
                    winBtn.textContent = `Start ${hrs}h Wake-Up Timer`;
                } else {
                    winBtn.textContent = 'Start 4m Peaceful Warrior';
                }
            }

            document.querySelectorAll('.morning-preset-btn').forEach((btn) => {
                const active = btn.getAttribute('data-mpreset') === p.key;
                btn.className = active
                    ? 'morning-preset-btn py-2 px-1.5 rounded-xl border text-center transition-all active:scale-95 bg-sage-500/20 border-sage-400/60 text-sage-300'
                    : 'morning-preset-btn py-2 px-1.5 rounded-xl border text-center transition-all active:scale-95 bg-surfaceLight border-borderZen text-gray-400';
            });
        }

        function launchMorningWindowTimer() {
            const p = MORNING_PRESETS[state.morningPreset] || MORNING_PRESETS['2h'];
            if (p.wakeMinutes > 0) {
                const hrs = p.wakeMinutes / 60;
                launchTimerFromSchedule(p.wakeMinutes, `Wake-Up Window (${hrs}h)`);
            } else {
                launchTimerFromSchedule(4, 'Peaceful Warrior Workout');
            }
        }

        function renderSchedule() {
            const wrapper = document.getElementById('schedule-blocks-wrapper');
            if (!wrapper) return;
            wrapper.innerHTML = '';
            const activePace = MORNING_PRESETS[state.morningPreset] || MORNING_PRESETS['2h'];
            const sections = getScheduleSections();

            sections.forEach((section) => {
                const doneCount = section.items.filter((it) => state.completedTasks.has(it.id)).length;
                const secEl = document.createElement('div');
                secEl.className = 'space-y-2.5';

                let itemsHTML = '';
                section.items.forEach((item) => {
                    const isDone = state.completedTasks.has(item.id);
                    const stretchDoneCount = state.completedStretches.size;

                    let paceBadgeHTML = '';
                    if (item.id === 'w1') {
                        paceBadgeHTML = `<span class="inline-block mt-1.5 px-2 py-0.5 rounded-md bg-sage-500/15 border border-sage-400/30 text-[10px] font-semibold text-sage-300">Wake: ${activePace.wakeTime}</span>`;
                    } else if (item.id === 'w2') {
                        paceBadgeHTML = `<span class="inline-block mt-1.5 px-2 py-0.5 rounded-md bg-sage-500/15 border border-sage-400/30 text-[10px] font-semibold text-sage-300">${activePace.w2Tag}</span>`;
                    } else if (item.id === 'w8') {
                        paceBadgeHTML = `<span class="inline-block mt-1.5 px-2 py-0.5 rounded-md bg-amberZen-500/15 border border-amberZen-400/30 text-[10px] font-semibold text-amberZen-300">Target Coffee: ${activePace.coffeeTime}</span>`;
                    }

                    let actionHTML = '';
                    if (item.action) {
                        const a = item.action;
                        const actionCall = a.type === 'timer'
                            ? `launchTimerFromSchedule(${a.minutes}, '${a.label.replace(/'/g, "\\'")}')`
                            : a.type === 'breath'
                                ? `launchBreathFromSchedule('${a.mode}', ${a.duration})`
                                : `switchTab('${a.tab}')`;

                        actionHTML = `
                            <button onclick="event.stopPropagation(); ${actionCall}" class="mt-2 inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z" />
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
                                </svg>
                                ${escapeHTML(a.label)}
                            </button>
                        `;
                    }

                    let stretchesHTML = '';
                    if (item.hasStretches) {
                        const listRows = STRETCHES.map((s, idx) => {
                            const sDone = state.completedStretches.has(idx);
                            return `
                                <button onclick="event.stopPropagation(); toggleStretch(${idx})" class="w-full flex items-center gap-2.5 px-3 py-2 rounded-xl text-left transition-all ${sDone ? 'bg-sage-500/10 text-sage-300' : 'bg-obsidian/60 text-gray-300 hover:bg-obsidian'}">
                                    <span class="w-4 h-4 rounded-md border flex items-center justify-center shrink-0 ${sDone ? 'bg-sage-500 border-sage-400 text-obsidian' : 'border-borderZen'}">
                                        ${sDone ? '<svg class="w-3 h-3" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>' : ''}
                                    </span>
                                    <span class="text-xs ${sDone ? 'line-through opacity-75' : ''}">${escapeHTML(s)}</span>
                                </button>
                            `;
                        }).join('');

                        stretchesHTML = `
                            <div class="mt-2.5">
                                <button onclick="event.stopPropagation(); toggleStretchesDrawer()" class="inline-flex items-center gap-2 px-3 py-1.5 rounded-lg bg-obsidian/80 border border-borderZen hover:border-sage-400/50 text-[11px] font-medium text-sage-300 transition-all active:scale-95">
                                    <span>${state.stretchesOpen ? 'Hide' : 'Open'} 10 Stretches + Joints</span>
                                    <span class="px-1.5 py-0.5 rounded-md bg-sage-500/15 text-[10px] tabular-nums">${stretchDoneCount}/${STRETCHES.length}</span>
                                </button>
                                <div class="${state.stretchesOpen ? '' : 'hidden'} mt-2.5 space-y-1.5 pt-2 border-t border-borderZen/60">
                                    ${listRows}
                                </div>
                            </div>
                        `;
                    }

                    itemsHTML += `
                        <div onclick="toggleTask('${item.id}')" class="cursor-pointer rounded-2xl p-4 border transition-all ${isDone ? 'bg-surface/60 border-sage-500/35' : 'bg-surface border-borderZen hover:border-borderZen/90'}">
                            <div class="flex items-start gap-3">
                                <div class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition-all ${isDone ? 'bg-sage-500 border-sage-400 text-obsidian' : 'border-borderZen bg-obsidian/60'}">
                                    ${isDone ? '<svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" /></svg>' : ''}
                                </div>
                                <div class="flex-1 min-w-0">
                                    <h3 class="text-sm font-medium leading-snug ${isDone ? 'line-through text-gray-400' : 'text-gray-100'}">${escapeHTML(item.title)}</h3>
                                    ${paceBadgeHTML}
                                    <p class="text-xs text-gray-400 mt-1 leading-relaxed">${escapeHTML(item.detail)}</p>
                                    ${actionHTML}
                                    ${stretchesHTML}
                                </div>
                            </div>
                        </div>
                    `;
                });

                secEl.innerHTML = `
                    <div class="flex items-end justify-between px-1">
                        <div>
                            <h2 class="text-sm font-semibold uppercase tracking-wider ${section.accent}">${section.title}</h2>
                            <p class="text-xs text-gray-400">${section.subtitle}</p>
                        </div>
                        <span class="text-xs font-medium text-gray-400 tabular-nums">${doneCount}/${section.items.length}</span>
                    </div>
                    <div class="space-y-2.5">${itemsHTML}</div>
                `;
                wrapper.appendChild(secEl);
            });

            updateProgressBar();
            updateGlanceCard();
        }

        function toggleTask(id) {
            if (state.completedTasks.has(id)) {
                state.completedTasks.delete(id);
            } else {
                state.completedTasks.add(id);
                playSoftChime('E5');
            }
            saveState();
            renderSchedule();
        }

        function toggleStretchesDrawer() {
            state.stretchesOpen = !state.stretchesOpen;
            renderSchedule();
        }

        function toggleStretch(idx) {
            if (state.completedStretches.has(idx)) {
                state.completedStretches.delete(idx);
            } else {
                state.completedStretches.add(idx);
            }
            if (state.completedStretches.size === STRETCHES.length) {
                state.completedTasks.add('w5');
                playSoftChime('G5');
                showToast('All 10 stretches & joint rotations complete!');
            }
            saveState();
            renderSchedule();
        }

        function launchTimerFromSchedule(minutes, label) {
            selectPracticePreset(minutes, label);
            switchTab('timers');
            showToast(`Loaded ${minutes}m — ${label}`);
        }

        function launchBreathFromSchedule(mode, duration) {
            selectBreathMode(mode);
            setBreathDuration(duration);
            switchTab('breath');
            showToast(`Breathwork ready (${duration} min)`);
        }

        function updateProgressBar() {
            const bar = document.getElementById('daily-progress-bar');
            const text = document.getElementById('daily-progress-text');
            if (!bar || !text) return;

            if (state.sundayMode) {
                bar.style.width = '100%';
                text.textContent = 'Rest Day';
                return;
            }

            const total = getScheduleSections().reduce((acc, s) => acc + s.items.length, 0);
            const done = state.completedTasks.size;
            const pct = total > 0 ? Math.round((done / total) * 100) : 0;
            bar.style.width = `${pct}%`;
            text.textContent = `${pct}% Locked In`;
        }

        function getNextIncompleteItem() {
            for (const section of getScheduleSections()) {
                for (const item of section.items) {
                    if (!state.completedTasks.has(item.id)) {
                        return { section, item };
                    }
                }
            }
            return null;
        }

        function completeNextTask() {
            const next = getNextIncompleteItem();
            if (!next) {
                showToast('Every block in your schedule is complete today!');
                return;
            }
            toggleTask(next.item.id);
        }

        function updateGlanceCard() {
            const titleEl = document.getElementById('glance-next-title');
            const secEl = document.getElementById('glance-next-section');
            const btnEl = document.getElementById('glance-next-check-btn');
            const waterEl = document.getElementById('glance-water');
            const cupEl = document.getElementById('glance-cup');
            const fastEl = document.getElementById('glance-fast');
            if (!titleEl || !secEl || !btnEl) return;

            if (state.sundayMode) {
                titleEl.textContent = 'Total Rest Day — Just Sit & Be Present';
                secEl.textContent = 'Sunday Rest • Unhurried family time';
                btnEl.classList.add('hidden');
            } else {
                const next = getNextIncompleteItem();
                if (next) {
                    titleEl.textContent = next.item.title;
                    secEl.textContent = `${next.section.title} • Tap Mark Done when finished`;
                    btnEl.classList.remove('hidden');
                } else {
                    titleEl.textContent = 'All Schedule Blocks Complete';
                    secEl.textContent = 'Bunker Mode locked in for the day';
                    btnEl.classList.add('hidden');
                }
            }

            if (waterEl) waterEl.textContent = `${state.waterOz} / 32 oz`;

            if (cupEl) {
                if (state.sip.running) {
                    cupEl.textContent = `Sip ${formatMMSS(state.sip.remainingSec)}`;
                } else if (!state.sip.lastCupFinishedAt) {
                    cupEl.textContent = 'Clear';
                } else {
                    const elapsedMin = Math.max(0, Math.floor((Date.now() - state.sip.lastCupFinishedAt) / 60000));
                    if (elapsedMin < 120) {
                        const waitMin = 120 - elapsedMin;
                        cupEl.textContent = `Wait ${Math.floor(waitMin / 60)}h ${waitMin % 60}m`;
                    } else {
                        cupEl.textContent = 'Ready (2h+)';
                    }
                }
            }

            if (fastEl) {
                if (!state.fast.startedAt) {
                    fastEl.textContent = `8:00 PM (${state.fast.goalHours}h)`;
                } else if (Date.now() < state.fast.startedAt) {
                    fastEl.textContent = 'Starts 8 PM';
                } else {
                    const elSec = Math.floor((Date.now() - state.fast.startedAt) / 1000);
                    const hrs = Math.floor(elSec / 3600);
                    const mins = Math.floor((elSec % 3600) / 60);
                    fastEl.textContent = `${hrs}h ${mins}m / ${state.fast.goalHours}h`;
                }
            }
        }

        /* =====================================================================
           8. SUNDAY TOTAL REST DAY & RESET MODAL
           ===================================================================== */
        function updateSundayUI() {
            const toggle = document.getElementById('sunday-toggle');
            const knob = document.getElementById('sunday-toggle-knob');
            const banner = document.getElementById('sunday-rest-banner');
            const wrapper = document.getElementById('schedule-blocks-wrapper');
            const peekBtn = document.getElementById('sunday-peek-btn');
            if (!toggle || !knob || !banner || !wrapper) return;

            toggle.setAttribute('aria-checked', String(state.sundayMode));
            toggle.classList.toggle('bg-sage-500/40', state.sundayMode);
            toggle.classList.toggle('bg-surfaceLight', !state.sundayMode);
            knob.classList.toggle('translate-x-5', state.sundayMode);
            knob.classList.toggle('translate-x-0', !state.sundayMode);
            knob.classList.toggle('bg-sage-300', state.sundayMode);
            knob.classList.toggle('bg-gray-400', !state.sundayMode);

            banner.classList.toggle('hidden', !state.sundayMode);
            wrapper.classList.toggle('hidden', state.sundayMode && !state.sundayPeek);
            if (peekBtn) {
                peekBtn.textContent = state.sundayPeek ? 'Hide Weekday Schedule' : 'View Schedule Anyway';
            }
            updateProgressBar();
            updateGlanceCard();
        }

        function toggleSundayMode() {
            state.sundayMode = !state.sundayMode;
            state.sundayPeek = false;
            saveState();
            updateSundayUI();
            showToast(state.sundayMode ? 'Sunday Total Rest Day active' : 'Full Bunker Mode schedule active');
        }

        function toggleSundaySchedulePreview() {
            state.sundayPeek = !state.sundayPeek;
            updateSundayUI();
        }

        function openResetModal() {
            const m = document.getElementById('reset-modal');
            if (m) {
                m.classList.remove('hidden');
                m.classList.add('flex');
            }
        }

        function closeResetModal() {
            const m = document.getElementById('reset-modal');
            if (m) {
                m.classList.add('hidden');
                m.classList.remove('flex');
            }
        }

        function confirmResetSchedule() {
            state.completedTasks.clear();
            state.completedStretches.clear();
            saveState();
            renderSchedule();
            closeResetModal();
            showToast("Today's checklist reset");
        }

        /* =====================================================================
           9. REPEATING MINDFULNESS BELL & 3 SLOW DEEP BREATHS OVERLAY
           ===================================================================== */
        function setBellInterval(minutes) {
            state.bell.intervalMin = minutes;
            state.bell.remainingSec = minutes * 60;
            if (state.bell.running) {
                state.bell.endAt = Date.now() + minutes * 60000;
            } else {
                state.bell.endAt = null;
            }
            saveState();
            updateBellUI();
            showToast(`Mindfulness Bell set to every ${minutes}m`);
        }

        function toggleMindfulnessBell() {
            ensureAudioUnlocked();
            state.bell.running = !state.bell.running;
            if (state.bell.running) {
                if (state.bell.remainingSec <= 0) {
                    state.bell.remainingSec = state.bell.intervalMin * 60;
                }
                state.bell.endAt = Date.now() + state.bell.remainingSec * 1000;
                showToast(`Mindfulness Bell started (${state.bell.intervalMin}m)`);
            } else {
                if (state.bell.endAt) {
                    state.bell.remainingSec = Math.max(1, Math.ceil((state.bell.endAt - Date.now()) / 1000));
                }
                state.bell.endAt = null;
                showToast('Mindfulness Bell paused');
            }
            saveState();
            updateBellUI();
        }

        function updateBellUI() {
            const display = document.getElementById('bell-main-display');
            const headerTime = document.getElementById('header-bell-time');
            const headerPill = document.getElementById('header-bell-pill');
            const badge = document.getElementById('bell-status-badge');
            const btn = document.getElementById('bell-start-btn');

            const formatted = formatMMSS(state.bell.remainingSec);
            if (display) display.textContent = formatted;
            if (headerTime) headerTime.textContent = formatted;

            if (headerPill) {
                headerPill.classList.toggle('border-amberZen-400/70', state.bell.running);
                headerPill.classList.toggle('bg-amberZen-500/15', state.bell.running);
                headerPill.classList.toggle('bg-surfaceLight', !state.bell.running);
                headerPill.classList.toggle('border-borderZen', !state.bell.running);
            }

            if (badge) {
                badge.textContent = state.bell.running ? 'Active' : 'Paused';
                badge.className = state.bell.running
                    ? 'px-2.5 py-1 rounded-full text-[11px] font-medium bg-amberZen-500/20 text-amberZen-300 border border-amberZen-400/50'
                    : 'px-2.5 py-1 rounded-full text-[11px] font-medium bg-surfaceLight text-gray-400 border border-borderZen';
            }

            if (btn) {
                btn.textContent = state.bell.running ? 'Pause Bell' : `Start ${state.bell.intervalMin}m Bell`;
            }

            document.querySelectorAll('.bell-min-btn').forEach((b) => {
                const active = Number(b.getAttribute('data-bell-min')) === state.bell.intervalMin;
                b.className = active
                    ? 'bell-min-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-amberZen-500/20 text-amberZen-300 border border-amberZen-400/50'
                    : 'bell-min-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-surfaceLight text-gray-400 border border-borderZen';
            });
        }

        function spawnBellRipple() {
            const container = document.getElementById('bell-ripple-container');
            if (!container) return;
            const ring = document.createElement('div');
            ring.className = 'w-28 h-28 rounded-full border-2 border-amberZen-400/70 bell-ripple';
            container.appendChild(ring);
            setTimeout(() => ring.remove(), 2300);
        }

        function inviteBell(manualTrigger = false) {
            playSingingBowl();
            spawnBellRipple();
            const modal = document.getElementById('bell-modal');
            if (modal) {
                modal.classList.remove('hidden');
                modal.classList.add('flex');
            }
            startBellThreeBreaths(false);
        }

        function startBellThreeBreaths(withChime = false) {
            if (bellBreathInterval) {
                clearInterval(bellBreathInterval);
                bellBreathInterval = null;
            }
            if (withChime) playSoftChime('D4');

            const orb = document.getElementById('bell-breath-orb');
            const phaseEl = document.getElementById('bell-breath-phase');
            const countEl = document.getElementById('bell-breath-count');
            const statusEl = document.getElementById('bell-breath-status');
            const dots = [
                document.getElementById('bell-dot-1'),
                document.getElementById('bell-dot-2'),
                document.getElementById('bell-dot-3')
            ];

            let breathNum = 1;
            let phase = 'inhale';
            let secLeft = 4;

            function paintDots(current, allDone = false) {
                dots.forEach((dot, i) => {
                    if (!dot) return;
                    const num = i + 1;
                    if (allDone || num < current) {
                        dot.className = 'w-2.5 h-2.5 rounded-full bg-sage-400 border border-sage-300 transition-all duration-300';
                    } else if (num === current) {
                        dot.className = 'w-3 h-3 rounded-full bg-amberZen-400 border border-amberZen-300 shadow-[0_0_8px_rgba(251,191,36,0.7)] transition-all duration-300';
                    } else {
                        dot.className = 'w-2.5 h-2.5 rounded-full bg-surfaceLight border border-borderZen transition-all duration-300';
                    }
                });
            }

            function applyPhaseVisual() {
                paintDots(breathNum, false);
                if (phaseEl) phaseEl.textContent = phase === 'inhale' ? 'Inhale' : 'Exhale';
                if (countEl) countEl.textContent = String(secLeft);
                if (statusEl) {
                    statusEl.textContent = phase === 'inhale'
                        ? `Breath ${breathNum} of 3 — Inhale slowly (4s)`
                        : `Breath ${breathNum} of 3 — Soften & exhale (6s)`;
                    statusEl.className = phase === 'inhale'
                        ? 'text-xs text-amberZen-300 font-medium mt-1.5'
                        : 'text-xs text-sage-300 font-medium mt-1.5';
                }
                if (orb) {
                    if (phase === 'inhale') {
                        orb.style.transitionDuration = '4s';
                        orb.style.transform = 'scale(1.42)';
                        orb.classList.remove('bg-sage-500/20', 'border-sage-400/70');
                        orb.classList.add('bg-amberZen-500/25', 'border-amberZen-400/80');
                    } else {
                        orb.style.transitionDuration = '6s';
                        orb.style.transform = 'scale(0.85)';
                        orb.classList.remove('bg-amberZen-500/25', 'border-amberZen-400/80');
                        orb.classList.add('bg-sage-500/20', 'border-sage-400/70');
                    }
                }
            }

            if (orb) {
                orb.style.transitionDuration = '0.2s';
                orb.style.transform = 'scale(0.85)';
            }
            setTimeout(() => applyPhaseVisual(), 80);

            bellBreathInterval = setInterval(() => {
                secLeft -= 1;
                if (secLeft > 0) {
                    if (countEl) countEl.textContent = String(secLeft);
                    return;
                }

                if (phase === 'inhale') {
                    phase = 'exhale';
                    secLeft = 6;
                    playSoftChime('E4');
                    applyPhaseVisual();
                } else {
                    if (breathNum < 3) {
                        breathNum += 1;
                        phase = 'inhale';
                        secLeft = 4;
                        playSoftChime('A4');
                        applyPhaseVisual();
                    } else {
                        clearInterval(bellBreathInterval);
                        bellBreathInterval = null;
                        paintDots(4, true);
                        playSoftChime('D5');
                        if (phaseEl) phaseEl.textContent = 'Present';
                        if (countEl) countEl.textContent = '✓';
                        if (statusEl) {
                            statusEl.textContent = '3 slow breaths complete — grounded & clear';
                            statusEl.className = 'text-xs text-sage-300 font-medium mt-1.5';
                        }
                        if (orb) {
                            orb.style.transitionDuration = '1.2s';
                            orb.style.transform = 'scale(1.05)';
                        }
                    }
                }
            }, 1000);
        }

        function closeBellModal() {
            if (bellBreathInterval) {
                clearInterval(bellBreathInterval);
                bellBreathInterval = null;
            }
            const modal = document.getElementById('bell-modal');
            if (modal) {
                modal.classList.add('hidden');
                modal.classList.remove('flex');
            }
        }

        /* =====================================================================
           10. SINGLE-TASK PRACTICE TIMER
           ===================================================================== */
        function selectPracticePreset(minutes, label) {
            state.practice.running = false;
            state.practice.endAt = null;
            state.practice.totalSec = minutes * 60;
            state.practice.remainingSec = minutes * 60;
            state.practice.label = label;
            saveState();
            updatePracticeUI();
        }

        function adjustPracticeMinutes(delta) {
            const newTotal = Math.max(60, state.practice.totalSec + delta * 60);
            const newRem = Math.max(60, state.practice.remainingSec + delta * 60);
            state.practice.totalSec = Math.max(newTotal, newRem);
            state.practice.remainingSec = newRem;
            if (state.practice.running) {
                state.practice.endAt = Date.now() + state.practice.remainingSec * 1000;
            }
            saveState();
            updatePracticeUI();
        }

        function togglePracticeTimer() {
            ensureAudioUnlocked();
            if (state.practice.remainingSec <= 0) {
                state.practice.remainingSec = state.practice.totalSec;
            }
            state.practice.running = !state.practice.running;
            if (state.practice.running) {
                state.practice.endAt = Date.now() + state.practice.remainingSec * 1000;
                playSoftChime('A4');
            } else {
                if (state.practice.endAt) {
                    state.practice.remainingSec = Math.max(1, Math.ceil((state.practice.endAt - Date.now()) / 1000));
                }
                state.practice.endAt = null;
            }
            saveState();
            updatePracticeUI();
        }

        function resetPracticeTimer() {
            state.practice.running = false;
            state.practice.endAt = null;
            state.practice.remainingSec = state.practice.totalSec;
            saveState();
            updatePracticeUI();
            showToast('Practice timer reset');
        }

        function updatePracticeUI() {
            const display = document.getElementById('practice-time-display');
            const sublabel = document.getElementById('practice-sublabel');
            const ring = document.getElementById('practice-ring');
            const btn = document.getElementById('practice-start-btn');

            if (display) display.textContent = formatClockDuration(state.practice.remainingSec);
            if (sublabel) sublabel.textContent = state.practice.label;

            if (ring) {
                const ratio = state.practice.totalSec > 0
                    ? Math.max(0, Math.min(1, state.practice.remainingSec / state.practice.totalSec))
                    : 0;
                const offset = RING_CIRCUMFERENCE * (1 - ratio);
                ring.style.strokeDashoffset = offset.toFixed(2);
            }

            if (btn) {
                btn.textContent = state.practice.running ? 'Pause Practice' : 'Start Practice Block';
                btn.className = state.practice.running
                    ? 'flex-1 py-3.5 rounded-xl bg-amberZen-500 hover:bg-amberZen-400 text-obsidian font-semibold text-sm transition-all active:scale-95'
                    : 'flex-1 py-3.5 rounded-xl bg-sage-500 hover:bg-sage-400 text-obsidian font-semibold text-sm transition-all active:scale-95';
            }
        }

        /* =====================================================================
           11. GUIDED BREATHWORK PACER (4/6, 6/9, 10/15, 2/2 WAKE-UP)
           ===================================================================== */
        function selectBreathMode(modeKey) {
            if (!BREATH_MODES[modeKey]) return;
            stopBreathSession(false);
            state.breath.mode = modeKey;
            saveState();
            updateBreathUI();
        }

        function setBreathDuration(minutes) {
            stopBreathSession(false);
            state.breath.durationMin = minutes;
            state.breath.remainingSec = minutes * 60;
            saveState();
            updateBreathUI();
        }

        function toggleBreathSession() {
            ensureAudioUnlocked();
            if (state.breath.running) {
                stopBreathSession(true);
            } else {
                startBreathSession();
            }
        }

        function startBreathSession() {
            const cfg = BREATH_MODES[state.breath.mode];
            state.breath.running = true;
            if (state.breath.remainingSec <= 0) {
                state.breath.remainingSec = state.breath.durationMin * 60;
            }
            state.breath.phase = 'inhale';
            state.breath.phaseSecLeft = cfg.inhale;

            playSoftChime('A4');
            updateBreathUI();
            applyBreathOrbPhase('inhale', cfg.inhale);

            if (breathTickInterval) clearInterval(breathTickInterval);
            breathTickInterval = setInterval(() => {
                if (!state.breath.running) return;
                state.breath.remainingSec = Math.max(0, state.breath.remainingSec - 1);
                state.breath.phaseSecLeft -= 1;

                if (state.breath.remainingSec <= 0) {
                    stopBreathSession(false);
                    playSingingBowl();
                    showToast('Breathwork session complete');
                    return;
                }

                if (state.breath.phaseSecLeft <= 0) {
                    const modeCfg = BREATH_MODES[state.breath.mode];
                    if (state.breath.phase === 'inhale') {
                        state.breath.phase = 'exhale';
                        state.breath.phaseSecLeft = modeCfg.exhale;
                        playSoftChime('E4');
                        applyBreathOrbPhase('exhale', modeCfg.exhale);
                    } else {
                        state.breath.phase = 'inhale';
                        state.breath.phaseSecLeft = modeCfg.inhale;
                        playSoftChime('A4');
                        applyBreathOrbPhase('inhale', modeCfg.inhale);
                    }
                }
                updateBreathUI();
            }, 1000);
        }

        function stopBreathSession(resetRemaining = true) {
            state.breath.running = false;
            state.breath.phase = 'ready';
            state.breath.phaseSecLeft = 0;
            if (breathTickInterval) {
                clearInterval(breathTickInterval);
                breathTickInterval = null;
            }
            if (resetRemaining) {
                state.breath.remainingSec = state.breath.durationMin * 60;
            }
            const orb = document.getElementById('breath-orb');
            if (orb) {
                orb.style.transitionDuration = '0.8s';
                orb.style.transform = 'scale(0.85)';
            }
            updateBreathUI();
        }

        function applyBreathOrbPhase(phase, durationSec) {
            const orb = document.getElementById('breath-orb');
            if (!orb) return;
            orb.style.transitionDuration = `${durationSec}s`;
            orb.style.transform = phase === 'inhale' ? 'scale(1.48)' : 'scale(0.85)';
        }

        function updateBreathUI() {
            const cfg = BREATH_MODES[state.breath.mode];
            const remEl = document.getElementById('breath-session-remaining');
            const phaseEl = document.getElementById('breath-phase-text');
            const countEl = document.getElementById('breath-count-text');
            const noteEl = document.getElementById('breath-cue-note');
            const btn = document.getElementById('breath-start-btn');

            if (remEl) remEl.textContent = formatMMSS(state.breath.remainingSec);
            if (noteEl) noteEl.textContent = cfg.note;

            if (phaseEl) {
                phaseEl.textContent = !state.breath.running
                    ? 'Ready'
                    : (state.breath.phase === 'inhale' ? 'Inhale' : 'Exhale');
            }
            if (countEl) {
                countEl.textContent = state.breath.running ? String(state.breath.phaseSecLeft) : '—';
            }
            if (btn) {
                btn.textContent = state.breath.running ? 'Stop Breathing Session' : 'Start Breathing Session';
                btn.className = state.breath.running
                    ? 'w-full py-3.5 rounded-xl bg-amberZen-500 hover:bg-amberZen-400 text-obsidian font-semibold text-sm transition-all active:scale-95'
                    : 'w-full py-3.5 rounded-xl bg-sage-500 hover:bg-sage-400 text-obsidian font-semibold text-sm transition-all active:scale-95';
            }

            document.querySelectorAll('.breath-mode-btn').forEach((b) => {
                const active = b.getAttribute('data-breath') === state.breath.mode;
                b.className = active
                    ? 'breath-mode-btn p-2.5 rounded-xl border text-center transition-all bg-sage-500/20 border-sage-400/60 text-sage-300'
                    : 'breath-mode-btn p-2.5 rounded-xl border text-center transition-all bg-surfaceLight border-borderZen text-gray-400';
            });

            document.querySelectorAll('.breath-dur-btn').forEach((b) => {
                const active = Number(b.getAttribute('data-bdur')) === state.breath.durationMin;
                b.className = active
                    ? 'breath-dur-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-sage-500/20 text-sage-300 border border-sage-400/50'
                    : 'breath-dur-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-surfaceLight text-gray-400 border border-borderZen';
            });
        }

        /* =====================================================================
           12. RITUALS: COOL TAP WATER, 1-HR SIPPING/SPACING & INTERMITTENT FAST
           ===================================================================== */
        function adjustWater(delta) {
            state.waterOz = Math.max(0, Math.min(64, state.waterOz + delta));
            saveState();
            updateWaterUI();
            if (delta > 0 && state.waterOz === 16) {
                showToast('16 oz minimum reached!');
            } else if (delta > 0 && state.waterOz === 32) {
                showToast('32 oz morning hydration goal complete!');
            }
        }

        function resetWater() {
            state.waterOz = 0;
            saveState();
            updateWaterUI();
            showToast('Water count reset');
        }

        function updateWaterUI() {
            const ozEl = document.getElementById('water-oz-display');
            const barEl = document.getElementById('water-bar');
            if (ozEl) ozEl.textContent = String(state.waterOz);
            if (barEl) {
                const pct = Math.min(100, (state.waterOz / 32) * 100);
                barEl.style.width = `${pct}%`;
            }
            updateGlanceCard();
        }

        function toggleSipTimer() {
            ensureAudioUnlocked();
            state.sip.running = !state.sip.running;
            if (state.sip.running) {
                if (state.sip.remainingSec <= 0) state.sip.remainingSec = 3600;
                state.sip.endAt = Date.now() + state.sip.remainingSec * 1000;
                showToast('1-hour slow sipping started');
            } else {
                if (state.sip.endAt) {
                    state.sip.remainingSec = Math.max(1, Math.ceil((state.sip.endAt - Date.now()) / 1000));
                }
                state.sip.endAt = null;
                showToast('Sipping timer paused');
            }
            saveState();
            updateSipUI();
        }

        function finishCupNow(fromAutoFinish = false) {
            state.sip.running = false;
            state.sip.endAt = null;
            state.sip.remainingSec = 3600;
            state.sip.cupsToday += 1;
            state.sip.lastCupFinishedAt = Date.now();
            saveState();
            updateSipUI();
            if (fromAutoFinish) {
                playSingingBowl();
                showToast('1-hour cup finished — 2–3 hr spacing started');
            } else {
                playSoftChime('E5');
                showToast('1/2 cup logged — 2–3 hr spacing started');
            }
        }

        function resetCups() {
            state.sip.running = false;
            state.sip.endAt = null;
            state.sip.remainingSec = 3600;
            state.sip.cupsToday = 0;
            state.sip.lastCupFinishedAt = null;
            saveState();
            updateSipUI();
            showToast('Cup log reset');
        }

        function updateSipUI() {
            const badge = document.getElementById('cup-count-badge');
            const timeEl = document.getElementById('sip-time-display');
            const btn = document.getElementById('sip-start-btn');
            const bar = document.getElementById('sip-progress-bar');
            const pill = document.getElementById('spacing-status-pill');
            const detail = document.getElementById('spacing-detail-text');

            if (badge) {
                badge.textContent = `${state.sip.cupsToday} ${state.sip.cupsToday === 1 ? 'cup' : 'cups'} today`;
            }
            if (timeEl) timeEl.textContent = formatMMSS(state.sip.remainingSec);
            if (btn) btn.textContent = state.sip.running ? 'Pause Sip' : 'Start 1h Sip';
            if (bar) {
                const elapsedPct = Math.max(0, Math.min(100, ((3600 - state.sip.remainingSec) / 3600) * 100));
                bar.style.width = `${elapsedPct}%`;
            }

            if (!pill || !detail) return;

            if (!state.sip.lastCupFinishedAt) {
                pill.textContent = 'Clear for Cup';
                pill.className = 'text-[11px] font-semibold px-2 py-0.5 rounded-full bg-sage-500/20 text-sage-300';
                detail.textContent = 'No cup logged yet today. Remember: 1/2 hour after breakfast or 1 hour after midday meal.';
                updateGlanceCard();
                return;
            }

            const elapsedMin = Math.max(0, Math.floor((Date.now() - state.sip.lastCupFinishedAt) / 60000));
            const eH = Math.floor(elapsedMin / 60);
            const eM = elapsedMin % 60;
            const lastTimeStr = formatClockTime(state.sip.lastCupFinishedAt);

            if (elapsedMin < 120) {
                const waitMin = 120 - elapsedMin;
                const wH = Math.floor(waitMin / 60);
                const wM = waitMin % 60;
                pill.textContent = `Wait ${wH}h ${wM}m`;
                pill.className = 'text-[11px] font-semibold px-2 py-0.5 rounded-full bg-amberZen-500/20 text-amberZen-300';
                detail.textContent = `Last 1/2 cup finished at ${lastTimeStr} (${eH}h ${eM}m ago). Space next cup 2–3 hours out.`;
            } else if (elapsedMin < 180) {
                pill.textContent = '2h+ Window Open';
                pill.className = 'text-[11px] font-semibold px-2 py-0.5 rounded-full bg-sage-500/20 text-sage-300';
                detail.textContent = `Last 1/2 cup finished at ${lastTimeStr} (${eH}h ${eM}m ago). Minimum 2h spacing met (3h ideal).`;
            } else {
                pill.textContent = 'Clear (3h+)';
                pill.className = 'text-[11px] font-semibold px-2 py-0.5 rounded-full bg-sage-500/20 text-sage-300';
                detail.textContent = `Last 1/2 cup finished at ${lastTimeStr} (${eH}h ${eM}m ago). Full 3-hour spacing complete.`;
            }
            updateGlanceCard();
        }

        function setFastGoal(hours) {
            state.fast.goalHours = hours;
            saveState();
            updateFastUI();
            showToast(`Intermittent fast goal set to ${hours} hours`);
        }

        function startFastAt8PM() {
            const now = new Date();
            const target = new Date(now);
            target.setHours(20, 0, 0, 0);
            if (now.getHours() < 12) {
                target.setDate(target.getDate() - 1);
            }
            state.fast.startedAt = target.getTime();
            saveState();
            updateFastUI();
            showToast(Date.now() < state.fast.startedAt ? 'Fast scheduled for 8:00 PM tonight' : 'Fast anchored to 8:00 PM');
        }

        function toggleFastNow() {
            if (state.fast.startedAt) {
                state.fast.startedAt = null;
                showToast('Fast ended — enjoy your meal mindfully');
            } else {
                state.fast.startedAt = Date.now();
                showToast(`Fast started (${state.fast.goalHours}h goal)`);
            }
            saveState();
            updateFastUI();
        }

        function updateFastUI() {
            const elapsedEl = document.getElementById('fast-elapsed-display');
            const targetEl = document.getElementById('fast-target-time');
            const barEl = document.getElementById('fast-progress-bar');
            const startedEl = document.getElementById('fast-started-label');
            const remEl = document.getElementById('fast-remaining-label');
            const nowBtn = document.getElementById('fast-now-btn');

            document.querySelectorAll('.fast-goal-btn').forEach((b) => {
                const active = Number(b.getAttribute('data-fast-hrs')) === state.fast.goalHours;
                b.className = active
                    ? 'fast-goal-btn px-3 py-1 rounded-lg text-xs font-semibold bg-purple-500/25 text-purple-300 transition-all'
                    : 'fast-goal-btn px-3 py-1 rounded-lg text-xs font-semibold text-gray-400 transition-all';
            });

            if (!state.fast.startedAt) {
                if (elapsedEl) elapsedEl.textContent = '00:00:00';
                if (targetEl) targetEl.textContent = state.fast.goalHours === 13 ? '9:00 AM' : '12:00 PM';
                if (barEl) barEl.style.width = '0%';
                if (startedEl) startedEl.textContent = 'Not fasting';
                if (remEl) remEl.textContent = `Goal: ${state.fast.goalHours}h (from 8:00 PM)`;
                if (nowBtn) {
                    nowBtn.textContent = 'Start Fast Now';
                    nowBtn.className = 'py-3 rounded-xl bg-surfaceLight border border-borderZen text-gray-200 hover:bg-borderZen text-xs font-semibold transition-all active:scale-95';
                }
                updateGlanceCard();
                return;
            }

            const goalSec = state.fast.goalHours * 3600;
            const targetTs = state.fast.startedAt + goalSec * 1000;
            const startStr = formatClockTime(state.fast.startedAt);
            if (targetEl) targetEl.textContent = formatClockTime(targetTs);
            if (nowBtn) {
                nowBtn.textContent = 'End Fast';
                nowBtn.className = 'py-3 rounded-xl bg-red-500/15 border border-red-400/40 text-red-300 hover:bg-red-500/25 text-xs font-semibold transition-all active:scale-95';
            }

            const nowMs = Date.now();
            if (nowMs < state.fast.startedAt) {
                const untilMin = Math.ceil((state.fast.startedAt - nowMs) / 60000);
                const uH = Math.floor(untilMin / 60);
                const uM = untilMin % 60;
                if (elapsedEl) elapsedEl.textContent = '00:00:00';
                if (barEl) barEl.style.width = '0%';
                if (startedEl) startedEl.textContent = `Scheduled for ${startStr}`;
                if (remEl) remEl.textContent = `Starts in ${uH}h ${uM}m`;
                updateGlanceCard();
                return;
            }

            const elapsedSec = Math.floor((nowMs - state.fast.startedAt) / 1000);
            const pct = Math.min(100, (elapsedSec / goalSec) * 100);
            if (elapsedEl) elapsedEl.textContent = formatHHMMSS(elapsedSec);
            if (barEl) barEl.style.width = `${pct}%`;
            if (startedEl) startedEl.textContent = `Started at ${startStr}`;

            if (elapsedSec >= goalSec) {
                if (remEl) remEl.textContent = `${state.fast.goalHours}h Goal Reached ✓`;
            } else {
                const remSec = goalSec - elapsedSec;
                const rH = Math.floor(remSec / 3600);
                const rM = Math.floor((remSec % 3600) / 60);
                if (remEl) remEl.textContent = `${rH}h ${rM}m left`;
            }
            updateGlanceCard();
        }

        /* =====================================================================
           13. MASTER CLOCK LOOP (Reload-Proof Timestamp Reconciliation)
           ===================================================================== */
        function runMasterTick() {
            const now = Date.now();

            const today = getTodayDateKey();
            if (today !== state.dateKey) {
                state.dateKey = today;
                state.completedTasks.clear();
                state.completedStretches.clear();
                state.waterOz = 0;
                state.sip.cupsToday = 0;
                state.sundayMode = new Date().getDay() === 0;
                updateHeaderDate();
                renderSchedule();
                updateSundayUI();
                updateWaterUI();
                saveState();
            }

            if (state.bell.running && state.bell.endAt) {
                const diffSec = Math.ceil((state.bell.endAt - now) / 1000);
                if (diffSec <= 0) {
                    state.bell.endAt = now + state.bell.intervalMin * 60000;
                    state.bell.remainingSec = state.bell.intervalMin * 60;
                    saveState();
                    inviteBell(false);
                } else {
                    state.bell.remainingSec = diffSec;
                }
                updateBellUI();
            }

            if (state.practice.running && state.practice.endAt) {
                const diffSec = Math.ceil((state.practice.endAt - now) / 1000);
                if (diffSec <= 0) {
                    state.practice.running = false;
                    state.practice.endAt = null;
                    state.practice.remainingSec = 0;
                    saveState();
                    updatePracticeUI();
                    playSingingBowl();
                    showToast(`${state.practice.label} complete!`);
                } else {
                    state.practice.remainingSec = diffSec;
                    updatePracticeUI();
                }
            }

            if (state.sip.running && state.sip.endAt) {
                const diffSec = Math.ceil((state.sip.endAt - now) / 1000);
                if (diffSec <= 0) {
                    finishCupNow(true);
                } else {
                    state.sip.remainingSec = diffSec;
                    updateSipUI();
                }
            } else if (state.sip.lastCupFinishedAt) {
                updateSipUI();
            }

            if (state.fast.startedAt) {
                updateFastUI();
            }
        }

        /* =====================================================================
           14A. CALENDAR SYNC (.ICS + GOOGLE CALENDAR) & PWA REGISTRATION
           ===================================================================== */
        function getCalendarScheduleEvents() {
            const p = MORNING_PRESETS[state.morningPreset] || MORNING_PRESETS['2h'];
            const familyLabel = state.familyLabel || DEFAULT_FAMILY_LABEL;
            const events = [];

            if (p.key === '0h') {
                events.push({
                    id: 'morning-routine',
                    title: 'Bunker Mode: Wake Up & Morning Routine',
                    startH: 5, startM: 0, endH: 7, endM: 30,
                    timeLabel: '5:00 AM – 7:30 AM',
                    rrule: 'FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR,SA',
                    dayBadge: 'Mon–Sat',
                    description: 'Wake up (no snooze), 5–10m floor sit, 5m slow walk, cool tap water, energizing breathwork, PT gear, 4m Peaceful Warrior, 10 stretches + joint rotations, Siu Lim Tao, 20–30m Meditation + slow walk.'
                });
                events.push({
                    id: 'morning-coffee',
                    title: 'Bunker Mode: 1/2 Cup Coffee (1h Sip) & Police Call',
                    startH: 7, startM: 30, endH: 8, endM: 30,
                    timeLabel: '7:30 AM – 8:30 AM',
                    rrule: 'FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR,SA',
                    dayBadge: 'Mon–Sat',
                    description: 'Enjoy 1/2 cup tea or coffee slowly for 1 hour (1/2 hr after meal), switch Mindfulness Bell to 15m, 5–10m walking & nasal down-regulation breathing, 15–20m Police Call & Inspection, nature walk / daily business.'
                });
            } else if (p.key === '1h') {
                events.push({
                    id: 'wake-window',
                    title: 'Bunker Mode: 1-Hour Wake-Up Window',
                    startH: 5, startM: 0, endH: 6, endM: 0,
                    timeLabel: '5:00 AM – 6:00 AM',
                    rrule: 'FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR,SA',
                    dayBadge: 'Mon–Sat',
                    description: 'Wake up (no snooze), 5–10m floor meditation, 5m slow walking meditation outside, just sitting on bed or chair, and hydrate with 16–32 oz cool tap water.'
                });
                events.push({
                    id: 'morning-routine',
                    title: 'Bunker Mode: Morning Routine (2h 30m)',
                    startH: 6, startM: 0, endH: 8, endM: 30,
                    timeLabel: '6:00 AM – 8:30 AM',
                    rrule: 'FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR,SA',
                    dayBadge: 'Mon–Sat',
                    description: '3–5m waking breathwork, wash up & PT gear, 4m Peaceful Warrior Workout, 10 stretches + joint rotations, Siu Lim Tao, 20–30m Meditation + slow walking meditation.'
                });
                events.push({
                    id: 'morning-coffee',
                    title: 'Bunker Mode: 1/2 Cup Coffee (1h Sip) & Police Call',
                    startH: 8, startM: 30, endH: 9, endM: 30,
                    timeLabel: '8:30 AM – 9:30 AM',
                    rrule: 'FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR,SA',
                    dayBadge: 'Mon–Sat',
                    description: 'Enjoy 1/2 cup tea or coffee slowly for 1 hour (1/2 hr after meal), switch Mindfulness Bell to 15m, 5–10m walking & nasal down-regulation breathing, 15–20m Police Call & Inspection, nature walk / daily business.'
                });
            } else if (p.key === '2h') {
                events.push({
                    id: 'wake-window',
                    title: 'Bunker Mode: 2-Hour Wake-Up Window',
                    startH: 4, startM: 0, endH: 6, endM: 0,
                    timeLabel: '4:00 AM – 6:00 AM',
                    rrule: 'FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR,SA',
                    dayBadge: 'Mon–Sat',
                    description: 'Wake up (no snooze), 5–10m floor meditation, 5m slow walking meditation outside, just sitting on bed or chair, and hydrate with 16–32 oz cool tap water.'
                });
                events.push({
                    id: 'morning-routine',
                    title: 'Bunker Mode: Morning Routine (2h 30m)',
                    startH: 6, startM: 0, endH: 8, endM: 30,
                    timeLabel: '6:00 AM – 8:30 AM',
                    rrule: 'FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR,SA',
                    dayBadge: 'Mon–Sat',
                    description: '3–5m waking breathwork, wash up & PT gear, 4m Peaceful Warrior Workout, 10 stretches + joint rotations, Siu Lim Tao, 20–30m Meditation + slow walking meditation.'
                });
                events.push({
                    id: 'morning-coffee',
                    title: 'Bunker Mode: 1/2 Cup Coffee (1h Sip) & Police Call',
                    startH: 9, startM: 0, endH: 10, endM: 0,
                    timeLabel: '9:00 AM – 10:00 AM',
                    rrule: 'FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR,SA',
                    dayBadge: 'Mon–Sat',
                    description: 'Enjoy 1/2 cup tea or coffee slowly for 1 hour (1/2 hr after meal), switch Mindfulness Bell to 15m, 5–10m walking & nasal down-regulation breathing, 15–20m Police Call & Inspection, nature walk / daily business.'
                });
            } else {
                events.push({
                    id: 'wake-window',
                    title: 'Bunker Mode: 4-Hour Wake-Up Window',
                    startH: 4, startM: 0, endH: 8, endM: 0,
                    timeLabel: '4:00 AM – 8:00 AM',
                    rrule: 'FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR,SA',
                    dayBadge: 'Mon–Sat',
                    description: 'Wake up (no snooze), 5–10m floor meditation, 5m slow walking meditation outside, just sitting on bed or chair, and hydrate with 16–32 oz cool tap water.'
                });
                events.push({
                    id: 'morning-routine',
                    title: 'Bunker Mode: Morning Routine (2h 30m)',
                    startH: 8, startM: 0, endH: 10, endM: 30,
                    timeLabel: '8:00 AM – 10:30 AM',
                    rrule: 'FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR,SA',
                    dayBadge: 'Mon–Sat',
                    description: '3–5m waking breathwork, wash up & PT gear, 4m Peaceful Warrior Workout, 10 stretches + joint rotations, Siu Lim Tao, 20–30m Meditation + slow walking meditation.'
                });
                events.push({
                    id: 'morning-coffee',
                    title: 'Bunker Mode: 1/2 Cup Coffee (1h Sip) & Police Call',
                    startH: 11, startM: 0, endH: 12, endM: 0,
                    timeLabel: '11:00 AM – 12:00 PM',
                    rrule: 'FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR,SA',
                    dayBadge: 'Mon–Sat',
                    description: 'Enjoy 1/2 cup tea or coffee slowly for 1 hour (1/2 hr after meal), switch Mindfulness Bell to 15m, 5–10m walking & nasal down-regulation breathing, 15–20m Police Call & Inspection, nature walk / daily business.'
                });
            }

            events.push(
                {
                    id: 'midday-rest',
                    title: 'Bunker Mode: Lunch & 60m Deep Relaxation',
                    startH: 12, startM: 30, endH: 13, endM: 30,
                    timeLabel: '12:30 PM – 1:30 PM',
                    rrule: 'FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR,SA',
                    dayBadge: 'Mon–Sat',
                    description: 'Eat lunch when hungry, followed by 60 minutes of deep relaxation, then take care of daily business.'
                },
                {
                    id: 'afternoon-cup',
                    title: 'Bunker Mode: Afternoon 1/2 Cup (1 Hr After Meal)',
                    startH: 14, startM: 0, endH: 15, endM: 0,
                    timeLabel: '2:00 PM – 3:00 PM',
                    rrule: 'FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR,SA',
                    dayBadge: 'Mon–Sat',
                    description: 'Enjoy 1/2 cup warm tea or coffee 1 hour after lunch. Space 2–3 hours from your last cup and sip slowly for 1 hour like Thich Nhat Hanh. Take care of daily business.'
                },
                {
                    id: 'evening-fast',
                    title: 'Bunker Mode: Family Dinner & 8:00 PM Fast Start',
                    startH: 19, startM: 0, endH: 20, endM: 0,
                    timeLabel: '7:00 PM – 8:00 PM',
                    rrule: 'FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR,SA',
                    dayBadge: 'Mon–Sat',
                    description: 'Family dinner, then begin 13-hour or 16-hour intermittent fasting at 8:00 PM. Go to bed lightly hungry.'
                },
                {
                    id: 'evening-winddown',
                    title: `Bunker Mode: Wind-Down, Study & ${familyLabel}`,
                    startH: 20, startM: 0, endH: 21, endM: 0,
                    timeLabel: '8:00 PM – 9:00 PM',
                    rrule: 'FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR,SA',
                    dayBadge: 'Mon–Sat',
                    description: `5–10m breathing exercise (4/6, 6/9, or 10/15), Dharma talk or study from Thich Nhat Hanh, and unhurried relaxing time with ${familyLabel}.`
                },
                {
                    id: 'sunday-rest',
                    title: 'Bunker Mode: Sunday Total Rest Day',
                    startH: 9, startM: 0, endH: 10, endM: 0,
                    timeLabel: '9:00 AM Reminder',
                    rrule: 'FREQ=WEEKLY;BYDAY=SU',
                    dayBadge: 'Sundays',
                    isSunday: true,
                    description: `Sunday is 1 full Total Rest Day. Put the schedule down, just sit, walk slowly when you feel like it, and enjoy unhurried time with ${familyLabel}.`
                }
            );

            return events;
        }

        function formatICSLocalDateTime(baseDate, hour, minute) {
            const d = new Date(baseDate.getFullYear(), baseDate.getMonth(), baseDate.getDate(), hour, minute, 0);
            const pad = (n) => String(n).padStart(2, '0');
            return `${d.getFullYear()}${pad(d.getMonth() + 1)}${pad(d.getDate())}T${pad(d.getHours())}${pad(d.getMinutes())}00`;
        }

        function getAnchorDateForEvent(isSunday) {
            const now = new Date();
            const day = now.getDay();
            const anchor = new Date(now.getFullYear(), now.getMonth(), now.getDate());
            if (isSunday) {
                const daysUntilSun = (7 - day) % 7;
                anchor.setDate(anchor.getDate() + daysUntilSun);
            } else if (day === 0) {
                anchor.setDate(anchor.getDate() + 1);
            }
            return anchor;
        }

        function buildGoogleCalendarLink(ev) {
            const anchor = getAnchorDateForEvent(Boolean(ev.isSunday));
            const startStr = formatICSLocalDateTime(anchor, ev.startH, ev.startM);
            const endStr = formatICSLocalDateTime(anchor, ev.endH, ev.endM);
            return 'https://calendar.google.com/calendar/render?action=TEMPLATE'
                + `&text=${encodeURIComponent(ev.title)}`
                + `&dates=${startStr}/${endStr}`
                + `&recur=${encodeURIComponent('RRULE:' + ev.rrule)}`
                + `&details=${encodeURIComponent(ev.description)}`;
        }

        function buildCalendarICSContent() {
            const events = getCalendarScheduleEvents();
            const nowStamp = new Date().toISOString().replace(/[-:]/g, '').split('.')[0] + 'Z';
            const escapeICS = (txt) => String(txt)
                .replace(/\\/g, '\\\\')
                .replace(/\n/g, '\\n')
                .replace(/,/g, '\\,')
                .replace(/;/g, '\\;');

            const lines = [
                'BEGIN:VCALENDAR',
                'VERSION:2.0',
                'PRODID:-//Bunker Mode//Daily Practice Schedule//EN',
                'CALSCALE:GREGORIAN',
                'METHOD:PUBLISH'
            ];

            events.forEach((ev) => {
                const anchor = getAnchorDateForEvent(Boolean(ev.isSunday));
                const dtStart = formatICSLocalDateTime(anchor, ev.startH, ev.startM);
                const dtEnd = formatICSLocalDateTime(anchor, ev.endH, ev.endM);
                lines.push(
                    'BEGIN:VEVENT',
                    `UID:bunkermode-${ev.id}-${state.morningPreset}@bunkermode.app`,
                    `DTSTAMP:${nowStamp}`,
                    `DTSTART:${dtStart}`,
                    `DTEND:${dtEnd}`,
                    `RRULE:${ev.rrule}`,
                    `SUMMARY:${escapeICS(ev.title)}`,
                    `DESCRIPTION:${escapeICS(ev.description)}`,
                    'END:VEVENT'
                );
            });

            lines.push('END:VCALENDAR');
            return lines.join('\r\n');
        }

        function openCalendarModal() {
            const p = MORNING_PRESETS[state.morningPreset] || MORNING_PRESETS['2h'];
            const summaryEl = document.getElementById('calendar-pace-summary');
            const listEl = document.getElementById('calendar-events-list');

            if (summaryEl) {
                summaryEl.textContent = `Synced to ${p.label} • Wake ${p.wakeTime} • Coffee ${p.coffeeTime}`;
            }

            if (listEl) {
                const events = getCalendarScheduleEvents();
                listEl.innerHTML = events.map((ev) => {
                    const gcalUrl = buildGoogleCalendarLink(ev);
                    const badgeColor = ev.isSunday
                        ? 'bg-sage-500/20 text-sage-300'
                        : 'bg-surfaceLight text-gray-300';
                    return `
                        <a href="${gcalUrl}" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between gap-3 p-3 rounded-xl bg-obsidian/70 border border-borderZen hover:border-sky-400/50 transition-all active:scale-95">
                            <div class="min-w-0">
                                <div class="flex items-center gap-1.5">
                                    <span class="text-[10px] font-semibold px-1.5 py-0.5 rounded ${badgeColor}">${ev.dayBadge}</span>
                                    <span class="text-[11px] font-medium text-sky-300 tabular-nums">${ev.timeLabel}</span>
                                </div>
                                <div class="text-xs font-medium text-gray-100 truncate mt-1">${escapeHTML(ev.title.replace('Bunker Mode: ', ''))}</div>
                            </div>
                            <span class="shrink-0 px-2.5 py-1.5 rounded-lg bg-sky-500/15 border border-sky-400/35 text-[11px] font-semibold text-sky-300">
                                + Add
                            </span>
                        </a>
                    `;
                }).join('');
            }

            const m = document.getElementById('calendar-modal');
            if (m) {
                m.classList.remove('hidden');
                m.classList.add('flex');
            }
        }

        function closeCalendarModal() {
            const m = document.getElementById('calendar-modal');
            if (m) {
                m.classList.add('hidden');
                m.classList.remove('flex');
            }
        }

        function downloadCalendarICS() {
            try {
                const ics = buildCalendarICSContent();
                const blob = new Blob([ics], { type: 'text/calendar;charset=utf-8' });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = `BunkerMode_${state.morningPreset}_Schedule.ics`;
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                setTimeout(() => URL.revokeObjectURL(url), 1500);
                showToast('Downloading Bunker Mode calendar (.ics)...');
            } catch (e) {
                showToast('Preview blocked download — use + Add buttons or Copy .ics');
            }
        }

        function copyCalendarICS() {
            const ics = buildCalendarICSContent();
            let copied = false;
            try {
                const temp = document.createElement('textarea');
                temp.value = ics;
                temp.setAttribute('readonly', '');
                temp.style.position = 'fixed';
                temp.style.top = '-9999px';
                temp.style.left = '-9999px';
                document.body.appendChild(temp);
                temp.focus();
                temp.select();
                temp.setSelectionRange(0, temp.value.length);
                copied = document.execCommand('copy');
                document.body.removeChild(temp);
            } catch (e) {
                copied = false;
            }
            showToast(copied ? 'Calendar (.ics) copied! Save as BunkerMode.ics to import' : 'Use the + Add buttons below for Google Calendar');
        }

        function registerPWASupport() {
            try {
                // Inject crisp vector fallback icons so every browser tab & shortcut looks sharp
                const svgIcon = encodeURIComponent(
                    `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512">
                        <rect width="512" height="512" rx="112" fill="#0b0e0d"/>
                        <circle cx="256" cy="256" r="168" fill="none" stroke="#10b981" stroke-width="24"/>
                        <circle cx="256" cy="256" r="72" fill="#fbbf24" opacity="0.9"/>
                    </svg>`
                );
                const iconUri = `data:image/svg+xml;charset=utf-8,${svgIcon}`;

                if (!document.querySelector('link[rel="icon"]')) {
                    const iconLink = document.createElement('link');
                    iconLink.rel = 'icon';
                    iconLink.href = iconUri;
                    document.head.appendChild(iconLink);
                }
                if (!document.querySelector('link[rel="apple-touch-icon"]')) {
                    const appleIcon = document.createElement('link');
                    appleIcon.rel = 'apple-touch-icon';
                    appleIcon.href = iconUri;
                    document.head.appendChild(appleIcon);
                }

                // Register service worker when hosted over real HTTPS (GitHub Pages / Netlify)
                if (
                    'serviceWorker' in navigator
                    && window.location.protocol === 'https:'
                    && !window.location.hostname.includes('googleusercontent')
                ) {
                    navigator.serviceWorker.register('./sw.js').catch(() => {});
                }
            } catch (e) {}
        }

        /* =====================================================================
           14B. CHROME HOME SCREEN INSTALLATION & LOCAL FILE HELPER
           ===================================================================== */
        function isAppInstalledStandalone() {
            return window.matchMedia('(display-mode: standalone)').matches
                || window.navigator.standalone === true
                || document.referrer.startsWith('android-app://');
        }

        function isLocalContentFile() {
            return window.location.protocol === 'content:' || window.location.protocol === 'file:';
        }

        function updateInstallUI() {
            const banner = document.getElementById('chrome-install-banner');
            const bTitle = document.getElementById('chrome-install-title');
            const bDesc = document.getElementById('chrome-install-desc');
            const bBtn = document.getElementById('chrome-install-action-btn');

            const sCard = document.getElementById('settings-install-card');
            const sBadge = document.getElementById('settings-install-badge');
            const sStatus = document.getElementById('settings-install-status');
            const sInstallBtn = document.getElementById('settings-native-install-btn');
            const sLocalTools = document.getElementById('settings-local-file-tools');

            // Hide all install prompts when already running as an installed app or Play Store TWA
            if (isAppInstalledStandalone()) {
                if (banner) banner.classList.add('hidden');
                if (sCard) sCard.classList.add('hidden');
                return;
            }

            if (sCard) sCard.classList.remove('hidden');

            if (deferredInstallPrompt) {
                // Hosted on HTTPS & Chrome is ready for 1-tap native install
                if (sBadge) sBadge.textContent = 'Ready to Install';
                if (sStatus) sStatus.textContent = 'Tap below to install Bunker Mode directly to your Android home screen with full-screen app mode.';
                if (sInstallBtn) sInstallBtn.classList.remove('hidden');
                if (sLocalTools) sLocalTools.classList.add('hidden');

                if (banner && !installBannerDismissed) {
                    if (bTitle) bTitle.textContent = 'Install Bunker Mode on Your Phone';
                    if (bDesc) bDesc.textContent = 'Tap below to add Bunker Mode to your home screen as a full-screen app.';
                    if (bBtn) bBtn.textContent = 'Install App Now';
                    banner.classList.remove('hidden');
                }
            } else if (isLocalContentFile()) {
                // Opened from Android local storage (content:// or file://)
                if (sBadge) sBadge.textContent = 'Local File';
                if (sStatus) sStatus.textContent = 'You are viewing a local file (content://) in Chrome.';
                if (sInstallBtn) sInstallBtn.classList.add('hidden');
                if (sLocalTools) sLocalTools.classList.remove('hidden');

                if (banner && !installBannerDismissed) {
                    if (bTitle) bTitle.textContent = 'Want to Install This on Your Home Screen?';
                    if (bDesc) bDesc.textContent = 'Chrome hides "Add to Home screen" for local content:// files. Tap below for the 1-minute HTTPS fix.';
                    if (bBtn) bBtn.textContent = 'How to Unlock Install';
                    banner.classList.remove('hidden');
                }
            } else if (window.location.protocol === 'https:' && !window.location.hostname.includes('googleusercontent')) {
                // Hosted on HTTPS, fallback manual Chrome menu guide
                if (sBadge) sBadge.textContent = 'HTTPS Ready';
                if (sStatus) sStatus.textContent = 'Tap Chrome menu (⋮) → Add to Home screen → Install to add Bunker Mode to your phone.';
                if (sInstallBtn) sInstallBtn.classList.add('hidden');
                if (sLocalTools) sLocalTools.classList.add('hidden');

                if (banner && !installBannerDismissed) {
                    if (bTitle) bTitle.textContent = 'Add Bunker Mode to Home Screen';
                    if (bDesc) bDesc.textContent = 'Tap Chrome menu (⋮) in the top right → Add to Home screen → Install.';
                    if (bBtn) bBtn.textContent = 'Open Install Guide';
                    banner.classList.remove('hidden');
                }
            } else {
                // Preview sandbox
                if (sBadge) sBadge.textContent = 'Preview Mode';
                if (sStatus) sStatus.textContent = 'Copy or download index.html below, host it on HTTPS (GitHub Pages or tiiny.host), and open it in Chrome to install.';
                if (sInstallBtn) sInstallBtn.classList.add('hidden');
                if (sLocalTools) sLocalTools.classList.remove('hidden');
                if (banner) banner.classList.add('hidden');
            }
        }

        function dismissInstallBanner() {
            installBannerDismissed = true;
            const banner = document.getElementById('chrome-install-banner');
            if (banner) banner.classList.add('hidden');
        }

        function handleBannerInstallClick() {
            if (deferredInstallPrompt) {
                triggerNativeInstall();
            } else {
                openSettingsModal();
            }
        }

        async function triggerNativeInstall() {
            if (!deferredInstallPrompt) {
                showToast('Tap Chrome ⋮ → Add to Home screen → Install');
                return;
            }
            try {
                deferredInstallPrompt.prompt();
                const res = await deferredInstallPrompt.userChoice;
                if (res && res.outcome === 'accepted') {
                    showToast('Bunker Mode installed to Home Screen!');
                    closeSettingsModal();
                }
                deferredInstallPrompt = null;
                updateInstallUI();
            } catch (e) {
                showToast('Tap Chrome ⋮ → Add to Home screen → Install');
            }
        }

        function buildCleanAppHTML() {
            const clone = document.documentElement.cloneNode(true);
            ['welcome-modal', 'bell-modal', 'reset-modal', 'settings-modal', 'calendar-modal'].forEach((id) => {
                const el = clone.querySelector(`#${id}`);
                if (el) {
                    el.classList.add('hidden');
                    el.classList.remove('flex');
                }
            });
            return '<!DOCTYPE html>\n' + clone.outerHTML;
        }

        function copyAppCode() {
            const htmlText = buildCleanAppHTML();
            let copied = false;
            try {
                const temp = document.createElement('textarea');
                temp.value = htmlText;
                temp.setAttribute('readonly', '');
                temp.style.position = 'fixed';
                temp.style.top = '-9999px';
                temp.style.left = '-9999px';
                document.body.appendChild(temp);
                temp.focus();
                temp.select();
                temp.setSelectionRange(0, temp.value.length);
                copied = document.execCommand('copy');
                document.body.removeChild(temp);
            } catch (e) {
                copied = false;
            }
            showToast(copied ? 'index.html copied! Ready to paste into GitHub Pages' : 'Unable to copy automatically — try Download File');
        }

        function downloadAppFile() {
            try {
                const blob = new Blob([buildCleanAppHTML()], { type: 'text/html;charset=utf-8' });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = 'index.html';
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                setTimeout(() => URL.revokeObjectURL(url), 1500);
                showToast('Downloading index.html...');
            } catch (e) {
                showToast('Use Copy index.html instead');
            }
        }

        /* =====================================================================
           15. APP INITIALIZATION & LIFECYCLE HOOKS
           ===================================================================== */
        window.addEventListener('beforeinstallprompt', (e) => {
            e.preventDefault();
            deferredInstallPrompt = e;
            updateInstallUI();
        });

        window.addEventListener('appinstalled', () => {
            deferredInstallPrompt = null;
            updateInstallUI();
            showToast('Bunker Mode added to your Home Screen!');
        });

        function handleUserGesture() {
            ensureAudioUnlocked();
            if (state.wakeLockDesired && !wakeLockSentinel) {
                requestWakeLock();
            }
        }
        document.addEventListener('pointerdown', handleUserGesture, { passive: true });
        document.addEventListener('keydown', handleUserGesture, { passive: true });

        document.addEventListener('visibilitychange', () => {
            if (document.visibilityState === 'visible') {
                runMasterTick();
                if (state.wakeLockDesired && !wakeLockSentinel) {
                    requestWakeLock();
                }
            }
        });

        window.onload = function () {
            registerPWASupport();
            loadState();
            updateHeaderDate();
            updateSoundUI();
            updatePersonalizationUI();
            updateMorningPaceUI();
            renderSchedule();
            updateSundayUI();
            updateBellUI();
            updatePracticeUI();
            updateBreathUI();
            updateWaterUI();
            updateSipUI();
            updateFastUI();
            updateWakeLockUI(
                state.wakeLockDesired,
                state.wakeLockDesired ? 'Tap screen to re-arm awake lock' : 'Helps the bell ring on time while open'
            );
            switchTab(state.activeTab);
            updateInstallUI();

            if (!state.hasSeenWelcome) {
                openWelcomeModal();
            }

            if (masterTickInterval) clearInterval(masterTickInterval);
            masterTickInterval = setInterval(runMasterTick, 1000);
        };
    </script>

</body></html>
