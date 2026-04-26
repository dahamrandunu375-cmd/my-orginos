# my-orginos
Create and sponsored by thina OS
<DOCTYPE html>
<html Lang="si">
<head>
    <meta charset="UTF-8">
    <meta name="viewpoint"
 content="width=device-width,
 initial-scale=1.0">
    <title>Originos Pro Experience</title>
      <style>
          * { box-sizing: border-box;
   -webkit-tap-highlight-color: 0; }
        body {background-color: #000;
        display:  flex;
        justify-content: center;
        height: 100vh;
        overflow: hidden;
        font-family: 'segment UI',
 sans-serif;}
        /* Phone Hardware */
        .phone-frame {
        width: 360px;
        height: 740px;
        border:-radius: 55px;
        position: relative;
        overflow: hidden;
        background: #000;
        box-shadow: 0 0 50px
rgba(255,255,255,0.1);}
        /* wallpaper & Screens */
        .screen {
          width: 100%;
          height:100%;
          background: url('https:// w0.peakpx.com/wallpaper/559/335/-wallpaper-origin-os-4-ocean-style.jpg') center/cover;
          position: relative;}
          /* 1. Lock screen */
          #lock-screen {
              position: absolute;
              inset: 0;
              background:rgba(0,0,0,0.25);
              backdrop-filter: blur(20px);
              z-index:2000;
              display: flex;
              flex-direction: column;
              transition: transform 0.8s
cubic-bezier(0.85, 0, 0.15, 1), opacity 0.5s;}              
