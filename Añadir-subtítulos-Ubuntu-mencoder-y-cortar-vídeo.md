opt="vbitrate=2160000:mbd=2:keyint=132:v4mv:vqmin=3:lumi_mask=0.07:dark_mask=0.2:scplx_mask=0.1:tcplx_mask=0.1:naq"
mencoder Cosmobike\ Show\ -\ speciale\ 2017\ MFI.mp4 -oac pcm -ovc lavc -sub subtitulos_cosmo.srt -subcp latin1 -subfont-text-scale 5 -lavcopts vcodec=mpeg4:vpass=1:$opt -o archivo_de_salida.avi

mencoder -ss 01:00:00 -endpos 02:00:00 -oac copy -ovc copy video.avi -o fragmento.avi
