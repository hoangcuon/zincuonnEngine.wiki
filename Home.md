Welcome to the zincuonnEngine wiki!

This engine is based off [Psych Engine](https://github.com/ShadowMario/FNF-PsychEngine/wiki) but I add some new things to .lua. Here are the things I add:

=-SHADERS-=

addChromaticAbberationEffect(camera:String, chromeOffset:Float = 0.005)

addScanlineEffect(camera:String, lockAlpha:Bool = false)

addGrainEffect(camera:String, grainSize:Float, lumAmount:Float, lockAlpha:Bool = false)

addTiltshiftEffect(camera:String, blurAmount:Float, center:Float)

addVCREffect(camera:String, glitchFactor:Float = 0.0, distortion:Bool = true, perspectiveOn:Bool = true, vignetteMoving:Bool = true)

addGlitchEffect(camera:String, waveSpeed:Float = 0.1, waveFrq:Float = 0.1, waveAmp:Float = 0.1)

addPulseEffect(camera:String, waveSpeed:Float = 0.1, waveFrq:Float = 0.1, waveAmp:Float = 0.1)

addDistortionEffect(camera:String, waveSpeed:Float = 0.1, waveFrq:Float = 0.1, waveAmp:Float = 0.1)

addInvertEffect(camera:String, lockAlpha:Bool = false)

addGreyscaleEffect(camera:String)

addGrayscaleEffect(camera:String)

add3DEffect(camera:String, xrotation:Float = 0, yrotation:Float = 0, zrotation:Float = 0, depth:Float = 0)

addBloomEffect(camera:String, intensity:Float = 0.35, blurSize:Float = 1.0)

clearEffects(camera:String)