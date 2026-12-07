---

title: "Can You Actually Trust an AQI Reading?"

description: "A Dive into AQI Readings, what they represent, trust and accuracy, with implications to measurement, reporting, diplomacy and public interest."

published: 2026-11-14

category: Air quality

tags: [accuracy,naqi,sensors,jammu,srinagar,leh]

author: Veer Pratap Singh(Lostless1907)

draft: false

cover: /images/posts/can-you-trust-an-aqi-reading/cover.png

coverCaption: An air quality monitoring station by CPCB, 40% of which are inactive[1]. Photo: The Quint.

---

# Can You Trust an AQI Reading?

> *And who knows which is which? And who is who?*

**Pink Floyd, Us and Them (1973)**

Over the years, a lot of AQI apps have become available to the public, all showing different readings, here we seek to explore a central thesis:

"India's air-quality crisis is also an information crisis. We cannot meaningfully understand, regulate or hold anyone accountable for air pollution if the systems responsible for measuring and reporting it are inadequate, opaque or insufficiently independent."

If the same air leads to vastly different information and scenarios, which one should one trust?

## The number on your screen

It's just post Diwali, the national media and people have finally put an onus on air pollution, the yearly cycle comes to it's climax, you open your AQI app, be that apple weather, AQI.in, or Breathe-OSS(thanks!). The number on your screen is big, one number, indicating the air pollution scenario in your locality. What measurements lie behind that number? Are the measurements even adequately incorporated? And if as so often in India, the number is high enough that a few of us care, who is responsible? How do we fix it?

The truth is, a lot of nuances lie behind that seemingly all encompassing number on our screens. Here we seek to deal with the measurements, machinery, failures, diplomacy, information gaps, idealism and more around that number.

## A number is not a measurement

Before we can decide whether an AQI reading is trustworthy, we must first understand what it actually represents. And perhaps more importantly, what it doesn't.

An Air Quality Index is, at its core, a way of simplifying a rather complicated problem. Air contains a multitude of pollutants, each with different sources, concentrations and effects on human health. Communicating all of these individually is hardly practical, so the AQI attempts to condense them into one comprehensible number.

India's National Air Quality Index (NAQI), introduced in 2015, accounts for eight pollutants: PM2.5, PM10, nitrogen dioxide (NO2), sulphur dioxide (SO2), carbon monoxide (CO), ozone (O3), ammonia (NH3) and lead (Pb).[2]

But there is a rather important distinction here. **Monitoring stations do not measure the AQI. They measure the concentrations of individual pollutants, from which the AQI is subsequently calculated.**

Take PM2.5, for instance. These are particulate matter particles with a diameter of 2.5 micrometres or less. Their concentration is measured in micrograms per cubic metre of air (µg/m³). This is an actual measurement. An AQI value of 180, on the other hand, is not a concentration of anything. It is an index derived from that measurement, according to a predefined scale.[4]

This conversion is done through what are known as breakpoints. Essentially, different concentration ranges correspond to different AQI values and categories. As pollutant concentrations increase, their corresponding sub-index increases as well. The process uses linear interpolation between these breakpoints, rather than simply assigning a category to every measurement.[2]

There is another important aspect to the calculation. The final AQI is not an average of the readings for all eight pollutants. It is determined by the highest valid pollutant sub-index. So, if a station reports a PM2.5 sub-index of 180, a PM10 sub-index of 120 and an NO2 sub-index of 60, the overall AQI will be 180.[2][3]

This is deliberate. A particularly harmful pollutant should not be obscured by comparatively lower readings of others. However, it also means that the final number alone tells us very little about the other pollutants present in the air.

And then there is the question of time. AQI readings are not necessarily representative of the air at the exact moment you check your phone. Different pollutants have different averaging periods. Under the Indian system, most pollutants use a 24-hour average, while carbon monoxide and ozone use an 8-hour average. The real-time readings are calculated using running averages, incorporating measurements from the preceding hours.[3]

There are also minimum data requirements before a station can produce an overall AQI. At least three pollutants must have sufficient data, one of which must be PM2.5 or PM10. Individual pollutant sub-indices require at least 16 hours of data.[3]

So, what does this tell us?

An AQI reading is not a complete representation of the air around you. It is a calculated index, based on a selection of pollutants, measured at a particular location, over particular periods of time, and processed according to a particular methodology.

None of this necessarily makes the AQI inaccurate or useless. It is a necessary simplification of a much more complicated subject. But it does mean that the reliability of the final number depends on considerably more than the calculation itself.

And that brings us to the more consequential question: **how reliable are the measurements that go into it in the first place?**

<figure>
  <img
    src="/images/posts/can-you-trust-an-aqi-reading/pollutants.png"
    alt="All Pollutants section in the Breathe-OSS App."
    loading="lazy"
  />
  <figcaption>
    All Pollutants section in the Breathe-OSS App.
    Source: Breathe-OSS Web App.
  </figcaption>
</figure>

## The machinery behind the number

So, we know what an AQI is, and how it is calculated. But where do the numbers actually come from?

Behind every reading is a monitoring station, a collection of instruments, and a system responsible for collecting, processing and reporting the data. It sounds fairly straightforward. In practice, however, there are quite a few things that can go wrong between the air outside and the number displayed on your phone.

### The stations themselves

India's monitoring network is made up of two broad kinds of stations: manual monitoring stations and Continuous Ambient Air Quality Monitoring Stations (CAAQMS).

The former collect air samples periodically, which are then analysed in laboratories. The latter are designed to operate continuously, using automated instruments to measure pollutant concentrations and transmit the resulting data to central systems. It is primarily these continuous stations that provide the real-time readings we see on AQI dashboards and applications.

A CAAQMS is considerably more than a box with a sensor on top. A typical station contains multiple analysers, sampling systems, calibration equipment, meteorological instruments, power backups and data acquisition systems. CPCB's own technical specifications run to dozens of pages, detailing everything from the sampling equipment to the station's power supply and data transmission infrastructure [5].

And this is where the first distinction matters: having a station installed is not the same as having a station that is operational, collecting reliable data and reporting it consistently.

### What exactly is being measured?

Different pollutants require different instruments and measurement techniques. Particulate matter, for instance, is measured using dedicated particulate analysers, while gases such as sulphur dioxide, nitrogen dioxide and ozone require their own analysers.

These instruments draw in ambient air through sampling systems, analyse it, and produce measurements at regular intervals. The data is then collected by a station computer and transmitted to the relevant central system.

The process is not particularly mysterious. What matters is that every stage depends on equipment functioning as intended. A faulty analyser, a blocked sampling line, an unstable power supply or an improperly maintained instrument can all affect the data being produced.

CPCB's technical specifications explicitly require operating procedures, maintenance schedules, calibration procedures and quality assurance documentation for these systems [5]. These are not optional niceties. They are part of what makes a measurement meaningful in the first place.

### Placement matters

Even a perfectly functioning instrument can produce a misleading picture if it is installed in the wrong place.

An air quality monitoring station is supposed to represent the pollution in its surrounding area, but the air is hardly uniform across a city. A station next to a busy road may record substantially different concentrations from one in a residential neighbourhood. Industrial areas, construction sites, open spaces and densely populated localities can all have very different pollution profiles.

This is why station placement is not simply a matter of finding an available rooftop and installing equipment. CPCB has published guidelines covering the selection and distribution of monitoring stations, including the pollutants to be monitored and the methods used [6].

The problem is that a station can only tell us about the air it samples. It cannot automatically represent an entire city, let alone everyone living in it. A city with a handful of stations may have an official AQI, but that does not mean every neighbourhood is adequately represented by it.

In February 2025, the Ministry of Environment, Forest and Climate Change was asked in Parliament whether monitoring stations were being assessed for compliance with siting guidelines, including their distance from buildings and trees. The Ministry confirmed that guidelines existed and that inspections were carried out with State Pollution Control Boards and Pollution Control Committees. It reported 70 station inspections during 2024 [7].

That is useful, but it also raises a question: how consistently are these requirements being enforced across a monitoring network spread over hundreds of cities?

### Calibration and maintenance

An instrument does not remain accurate simply because it was accurate when it was installed.

Over time, analysers can drift, components can deteriorate, sampling systems can become contaminated, and environmental conditions can affect measurements. Calibration is the process of checking an instrument against known reference values and correcting it where necessary. Without it, an instrument can continue producing numbers that look perfectly plausible while gradually becoming less reliable.

CPCB's 2019 technical specifications are quite explicit about this. They prescribe daily calibration checks, weekly precision checks, linearity checks every six weeks and full calibration every three months. They also require calibration records and associated quality assurance documentation to accompany the air quality data [5].

There is a distinction, however, between having a prescribed calibration schedule and actually following it. A guideline tells us what should happen. It does not, by itself, establish what happens at every station, how often maintenance is missed, or whether calibration records are publicly available.

And this is precisely the kind of information that ought to be accessible if the public is expected to trust the numbers being reported.

### From measurements to reported data

Once an instrument produces a reading, the process is still not over. The data has to be collected, checked, processed and transmitted before it becomes part of the AQI displayed to the public.

This is where quality assurance and data validation come in. Instruments can produce erroneous readings, communication systems can fail, and calibration or maintenance periods can affect the measurements being collected. A functioning monitoring network must be able to identify these events and distinguish valid observations from unreliable ones.

CPCB's technical specifications call for separate raw and corrected databases, automatic checks against calibration values, recorded instrument diagnostics, and a validation trail for changes made to the data [5]. In other words, the system is supposed to preserve the original measurements while documenting the corrections and decisions applied to them.

This distinction is particularly important. A reading being excluded or corrected is not necessarily evidence of manipulation. Sometimes it is exactly what responsible data management requires. What matters is whether the reason is documented, whether the original observation is retained, and whether the process can be independently examined.

Without that transparency, it becomes difficult to distinguish a legitimate quality-control decision from an unexplained gap in the record.

### The problem of availability

Finally, there is the question of whether the station is reporting at all.

Monitoring equipment requires electricity, maintenance, functioning analysers, trained personnel and a reliable connection to the central system. A failure at any point can interrupt the flow of data. And when data stops arriving, the public does not necessarily get a reading that says the station is unavailable. It may simply get no reading.

This is not a trivial distinction. A missing observation is not a clean observation, and the absence of a reported AQI does not mean the absence of pollution.

CPCB's own specifications recognise this problem, requiring systems to record data availability, report the percentage of data captured, retain diagnostic information and provide mechanisms for delayed data checks [5]. The CAQM has also recommended regular calibration and annual third-party performance audits of continuous monitoring stations, with audit logs made available online [8].

These recommendations point towards something fairly fundamental: the reliability of a monitoring network cannot be judged by how many stations have been installed. It must also be judged by how many actually function, how consistently they report, and how much of their data can be independently verified.

And so, we arrive at a rather uncomfortable question. If the infrastructure responsible for measuring our air has so many moving parts, how much of its performance can the public actually see?

## Why two apps rarely agree

Return to that post-Diwali morning where we began. You open Apple Weather, then AQI.in, then Breathe-OSS. All three are looking at the same city, at the same hour, yet they rarely give you the same number.

It is tempting to assume that at least two of them are wrong. Often, they are simply answering different questions.

### Different rulers

An AQI value is not a universal physical unit like a kilogram or a degree Celsius. It is a scale, and different countries draw their scales differently.

India's NAQI and the US EPA AQI do not share the same breakpoints, nor do they treat every pollutant identically [2, 9]. Under the US EPA's 2024 breakpoints, a 24-hour PM2.5 concentration of 55.4 µg/m³ already sits at the top of "Unhealthy for Sensitive Groups" (AQI 150), and 125.4 µg/m³ reaches AQI 200 [9]. Under India's NAQI, the categories and thresholds are calibrated differently [2]. Unless an app tells you which standard it is applying, you are comparing numbers from two different rulers.

### Different clocks

Even when two apps use the same scale, they rarely use the same time window.

As we saw earlier, India's official real-time AQI relies on 24-hour running averages for most pollutants [3]. Many global platforms, by contrast, use methods like the US EPA's NowCast, which takes up to 12 recent hourly concentrations and weights the most recent hours more heavily when air quality is changing rapidly [9].

When pollution spikes sharply, as it does during Diwali fireworks or a winter evening inversion, a 24-hour running average lags behind what you can visibly see outside your window. A NowCast-style reading reacts quickly; a 24-hour average smooths the spike out. Neither is necessarily lying, they are just measuring different slices of time.

### Different sources

Finally, not every app is looking at a physical sensor near you.

Official portals pull from CAAQMS stations. Independent networks, including Breathe-OSS, rely on their own ground-level sensor nodes. Consumer weather apps, however, frequently blend satellite estimates, meteorological models and sparse ground data to generate a number for every pin code, even in towns where no physical monitor exists. A modelled estimate is useful when ground data is absent, but it is not the same thing as a local measurement.

## The low-cost sensor trade-off

If official monitoring stations are expensive, sparse and frequently offline, with roughly 40% of CPCB's listed stations inactive at a given snapshot [1], the obvious question is why we do not simply deploy cheaper sensors everywhere.

That is the premise behind community and open-source networks. Instead of a multi-lakh reference station, you deploy compact optical sensors that use laser scattering to estimate particulate matter concentrations in real time. They are inexpensive enough to place in neighbourhoods, campuses and smaller cities like [Jammu](https://breatheoss.app/zone/jammu_city), [Srinagar](https://breatheoss.app/zone/srinagar) and [Leh](https://breatheoss.app/zone/zero-waste-ladakh) that would otherwise have little or no continuous monitoring at all.

### What they actually measure

Intellectual honesty requires admitting what these sensors are not.

Low-cost optical particle sensors do not measure mass directly the way gravimetric or beta-attenuation reference instruments do [10]. They shine a laser through a stream of air, count particles based on how much light they scatter, and infer mass from those counts.

That shortcut comes with real physical limitations. Because they rely on light scattering, optical sensors are sensitive to particle composition and **relative humidity** [10]. In foggy or humid conditions, precisely the conditions common across North Indian winters, water droplets can cause particles to swell, leading optical sensors to over-report PM2.5 concentrations. They also drift over time, and most compact units do not measure gaseous pollutants like NO2, SO2 or O3 at all.

### Why they still matter

Does that make low-cost sensors useless? Not at all. It means they have to be treated for what they are: screening and hyper-local trend tools rather than regulatory-grade reference instruments [9, 10].

When calibrated against reference monitors, or collocated and corrected for humidity, low-cost networks can capture local spikes, street-level variations and diurnal patterns that a single distant CAAQMS station will miss entirely [10]. The mistake is not using low-cost sensors. The mistake is pretending their raw output is equivalent to a reference station, or failing to publish the calibration and limitations alongside the data.

## The information crisis: reporting, diplomacy and public interest

This brings us back to our central thesis. India's air-quality crisis is not just a crisis of particulate matter; it is an information crisis.

### Reporting and the problem of opacity

As we saw with CPCB's own specifications, responsible data management requires separating raw and corrected databases, logging instrument diagnostics, and keeping a validation trail [5]. Yet to the public, most of that machinery remains invisible.

When a station goes offline, or when a spike disappears from a dashboard, citizens rarely see whether it was a routine calibration check, a power failure or an unexplained gap. A missing observation is not a clean observation, and without public audit logs, as the CAQM itself has recommended [8], it is impossible for an independent observer to tell the difference between legitimate quality control and convenient omission.

### Diplomacy and optics

Air quality numbers are no longer just scientific data; they are politically and economically sensitive.

Under the National Clean Air Programme (NCAP), 131 cities are tracked, ranked through the Swachh Vayu Survekshan, and rewarded with funding and "National Clean Air City" titles based on PM10 reductions [11]. City rankings, tourism, public perception and international comparisons all hinge on these numbers.

When the same institutions that are judged on air quality outcomes are also the primary gatekeepers of the monitoring data, incentives can easily become misaligned. Even without deliberate manipulation, there is very little institutional pressure to fix a broken analyser quickly or to highlight how many stations in a network are actually inactive.

### Public interest

You cannot fix what you cannot measure, and you cannot hold anyone accountable for what you cannot verify.

When people open three apps and see three different numbers, or when an official portal shows nothing at all during the worst week of winter, the result is not just confusion. It is erosion of trust. People either stop paying attention, or they rely on guesswork.  

This is why transparency is needed, and environmental data should be as public as possible, and it aids to the mission we build at Breathe.  
## References

[1] Ankita Tiwari, NDTV, *India's Air Pollution Watch Has Blind Spots: Inactive Monitoring Stations*, November 13, 2026. CPCB station-status dataset reviewed on November 12, 2026: 365 active, 257 inactive and 12 delayed out of 634 listed stations (40.5% inactive). [Article](https://www.ndtv.com/india-news/indias-air-pollution-watch-has-blind-spots-inactive-monitoring-stations-12322480).

[2] Central Pollution Control Board (CPCB), *National Air Quality Index: Final Report*, CUPS/82/2014-15, October 2014. Development and methodology of India's National Air Quality Index, including pollutant selection, breakpoint tables and sub-index calculation. [PDF](https://app.cpcbccr.com/ccr_docs/FINAL-REPORT_AQI_.pdf).

[3] Central Pollution Control Board (CPCB), *How is AQI Calculated?* Official technical explanation of AQI calculation, pollutant sub-indices, averaging periods, running averages and minimum data requirements. [PDF](https://www.cpcb.nic.in/displaypdf.php?id=bmF0aW9uYWwtYWlyLXF1YWxpdHktaW5kZXgvSG93X0FRSV9DYWxjdWxhdGVkLnBkZg==).

[4] United States Environmental Protection Agency (US EPA), *Particulate Matter (PM) Basics*. Definition and classification of PM2.5 and PM10. [Website](https://www.epa.gov/pm-pollution/particulate-matter-pm-basics).

[5] Central Pollution Control Board (CPCB), *Technical Specifications for Continuous Ambient Air Quality Monitoring (CAAQM) Station (Real Time)*, July 2019. Technical specifications covering station infrastructure, analysers, calibration, maintenance, data acquisition, validation and quality assurance. [PDF](https://cpcb.nic.in/openpdffile.php?id=TGF0ZXN0RmlsZS8yNjRfMTU2NTI1Nzg1OV9tZWRpYXBob3RvMTU0MDcucGRm).

[6] Central Pollution Control Board (CPCB), *Guidelines for Ambient Air Quality Monitoring*, April 2003. Guidelines concerning monitoring-site selection, station distribution, sampling methods, monitoring procedures and quality assurance. [PDF](https://cpcb.nic.in/openpdffile.php?id=UHVibGljYXRpb25GaWxlLzk5N18xNzM1NTM2Nzg4X21lZGlhcGhvdG8yNDM5LnBkZg==).

[7] Ministry of Environment, Forest and Climate Change (MoEFCC), Government of India, *Lok Sabha Parliamentary Response on Air Quality Monitoring Stations*, February 2025. Information concerning monitoring-station siting guidelines and inspections conducted during 2024. [Lok Sabha Questions Portal](https://sansad.in/ls/questions/questions-and-answers).

[8] Commission for Air Quality Management (CAQM), *Recommendations on Functioning of SPCBs/DPCC*. Recommendations concerning calibration, annual third-party performance audits and publicly accessible monitoring-station audit logs. [PDF](https://caqm.nic.in/WriteReadData/LINKS/SPCB_Functioning_Review1a5eb8ee-b6e5-44ac-84e7-c29d79638eec.pdf).

[9] United States Environmental Protection Agency (US EPA), *Air Quality Index (AQI) Basics and NowCast*. Explanation of US EPA PM2.5 breakpoints (2024 revision) and the NowCast weighting method for real-time reporting. [Website](https://aethair.io/standards/epa_aqi/).

[10] United States Environmental Protection Agency (US EPA), *The Enhanced Air Sensor Guidebook*, EPA/600/R-22/213, September 2022. Guidance on low-cost air sensor operation, optical particle counting limitations, humidity effects, collocation and calibration. [PDF](https://minextcities.org/wp-content/uploads/2023/01/ENHANCED-AIR-SENSOR-GUIDEBOOK.pdf).

[11] Ministry of Environment, Forest and Climate Change (MoEFCC) & Central Pollution Control Board (CPCB), *Guidelines for Ranking of Cities under NCAP (Swachh Vayu Survekshan)*, August 2022. Framework linking city air-quality rankings, PM10 reduction targets and financial incentives under the National Clean Air Programme. [PDF](https://prana.cpcb.gov.in/assets/pdf/Resources/Swachh_Vayu_Survekshan_15_aug_2022.pdf).



