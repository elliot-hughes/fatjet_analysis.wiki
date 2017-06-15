= Run ranges and luminosities =
I found the following (golden JSON) run ranges for each <code>jetht</code> subprocess by querying DAS (by hand). ''I started writing code to do this for me, but I got lazy.'' I used <code>brilcalc</code> to get the luminosities.

The sum total luminosity (2015 + 2016) is '''38.180 fb<sup>-1</sup>'''.

== JetHT 2015 ==
Luminosity mask: [https://cms-service-dqm.web.cern.ch/cms-service-dqm/CAF/certification/Collisions15/13TeV/Reprocessing/Cert_13TeV_16Dec2015ReReco_Collisions15_25ns_JSON.txt <code>Cert_13TeV_16Dec2015ReReco_Collisions15_25ns_JSON.txt</code>]

Normtag: <code>/afs/cern.ch/user/l/lumipro/public/Normtags/normtag_PHYSICS.json</code>
* '''Total''': 254231&ndash;260627, 2.258 fb<sup>-1</sup>
* <code>jetht15c</code>: 254231&ndash;254914, 0.017 fb<sup>-1</sup>
* <code>jetht15d</code>: 256630&ndash;260627, 2.241 fb<sup>-1</sup>

== JetHT 2016 ==
Luminosity mask: [https://cms-service-dqm.web.cern.ch/cms-service-dqm/CAF/certification/Collisions16/13TeV/ReReco/Final/Cert_271036-284044_13TeV_23Sep2016ReReco_Collisions16_JSON.txt <code>Cert_271036-284044_13TeV_23Sep2016ReReco_Collisions16_JSON.txt</code>]

Normtag: <code>/afs/cern.ch/user/l/lumipro/public/Normtags/normtag_PHYSICS.json</code>
* '''Total''': 273158&ndash;284044, 35.922 fb<sup>-1</sup>
* <code>jetht16b</code>: 273158&ndash;275376, 5.751 fb<sup>-1</sup>
* <code>jetht16c</code>: 275657&ndash;276283, 2.573 fb<sup>-1</sup>
* <code>jetht16d</code>: 276315&ndash;276811, 4.242 fb<sup>-1</sup>
* <code>jetht16e</code>: 276831&ndash;277420, 4.025 fb<sup>-1</sup>
* <code>jetht16f</code>: 277981&ndash;278808, 3.105 fb<sup>-1</sup>
* <code>jetht16g</code>: 278820&ndash;280385, 7.576 fb<sup>-1</sup>
* <code>jetht16ha</code>: 281613&ndash;284035, 8.435 fb<sup>-1</sup>
* <code>jetht16hb</code>: 284036&ndash;284044, 0.216 fb<sup>-1</sup>

= Calculating luminosities =
== Set up ==
In order to use <code>brilcalc</code>, you need to install <code>brilsw</code> and add a line to your <code>$PATH</code> variable. The instructions for this procedure are available on the [https://twiki.cern.ch/twiki/bin/view/TOTEM/CMSbril#How_to_download_luminosity_and_b CMS BRIL Twiki].

==Example ==
The full command to get the 2016 luminosity is
<pre>brilcalc lumi --normtag /afs/cern.ch/user/l/lumipro/public/Normtags/normtag_PHYSICS.json -i /afs/cern.ch/cms/CAF/CMSCOMM/COMM_DQM/certification/Collisions16/13TeV/ReReco/Final/Cert_271036-284044_13TeV_23Sep2016ReReco_Collisions16_JSON.txt -u /fb </pre>

== Resources ==
* [https://twiki.cern.ch/twiki/bin/view/CMS/TWikiLUM Official configuration Twiki page] (normtags, uncertainties)
* [https://twiki.cern.ch/twiki/bin/view/TOTEM/CMSbril CMS BRIL Twiki page] (installation, tool documentation)