<template>

  <div id="slider">
    <figure>
      <img src="../assets/ComboKimbapRamen.jpg">  
      <img src="../assets/ComboKimbapTteokbokki.jpg">
      <img src="../assets/ComboKimbapRamen.jpg">  
      <img src="../assets/ComboKimbapTteokbokki.jpg">
      <img src="../assets/ComboKimbapRamen.jpg">
      <img src="../assets/ComboKimbapTteokbokki.jpg">
      <img src="../assets/ComboKimbapRamen.jpg">
    </figure>
  </div>
 

  <router-view/>
  
</template>
  
<script>

  export default {
    name: 'HomeBody'
  }

</script>
  
<style scoped>


  #slider {
    overflow: hidden;
    margin-top: -5vh; /*to hide router on top */
  }

  #slider figure {
    position: relative;
    width: 700%;
    height: 100%;
    margin: 0;
    left: 0;
    object-fit: cover;
    animation: 77s slider infinite; 
  } 

  #slider figure img {
    float: left;
    width: 14.28%;  /* 100 / 7 including last image (dup of image1) */ 
    transform: translate3d(0, 0, 0); /* prevents potential flickering on some browsers */
    backface-visibility: hidden;
  }

 @keyframes slider {

    /* Calculation: Each image is displayed for 10s (static) and move in 1s (transition)
       Total steps are 7 (including the duplicate), but we have 6 transitions
       Each image's stop point percentage is (index * 11s / 77s * 100%)
       Move point is (index * 11s - 1s / 77s * 100%)
    */

    /* image 1 */
    0% {transform: translateX(0);}
    12.98% {transform: translateX(0);} /* 10s/77s*100, stay at 0% */
    14.28% {transform: translateX(-14.28%);} /* 11s/77s*100, move to image 2 */


    /* Image 2 */
    27.27% {transform: translateX(-14.28%);} /* stay at image 2 */
    28.57% {transform: translateX(-28.57%);} /* move to image 3 */


    /* Image 3 */
    41.55% {transform: translateX(-28.57%);} 
    42.85% {transform: translateX(-42.85%);}

    /* Image 4 */
    55.84% {transform: translateX(-42.85%);} 
    57.14% {transform: translateX(-57.14%);}   

    /* Image 5 */
    70.12% {transform: translateX(-57.14%);} 
    71.42% {transform: translateX(-71.42%);}   

    /* Image 6 */
    84.41% {transform: translateX(-71.42%);} 
    85.71% {transform: translateX(-85.71%);} 

    100% {transform: translateX(-85.71%);}  

 }



</style>