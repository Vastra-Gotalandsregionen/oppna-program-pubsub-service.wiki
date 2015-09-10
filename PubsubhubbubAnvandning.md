
1. Listar anv?ndningsomr?den f?r Pubsubhubbub

#Pubsubhubbub och indexering
Pubsubhubbub kan ist?llet med f?rdel anv?ndas f?r att driva indexering av dokument. S?kmotorn f?r d? vara en server som lyssnar p? uppdateringar fr?n fl?den. K?llsystemen implementerar signalering till pubsubhubbub vilket g?r att dokumenten blir indexerade v?ldigt snabbt och s?kmotorn slipper crawla in dokument. Detta inneb?r att lasten p? k?llsystemen (framf?rallt EpiServer) kommer minska betydligt.

F?rdelen ?r ocks? att ett protokoll kan anv?ndas b?de f?r att g?ra dokument s?kbara men ocks? f?r att signalera till andra system. 