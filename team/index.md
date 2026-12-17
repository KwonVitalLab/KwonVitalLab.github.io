---
title: Team
nav:
  order: 2
  tooltip: About our team
---

# Team
{:.center}

{%
  include button.html
  type="link"
  icon=""
  text="Team Photo"
  link="team/#team-photo"
%}


{% include section.html size="wide" %}

<!-- Director -->
{% include list.html data="members" component="portrait" filter="role =~ /director/" %}

<!-- Members -->
{% include section.html size="wide" %}

<!-- Research Scientist -->
{% include list.html data="members" component="portrait" filter="role =~ /research-scientist/ and alumni != true and visiting != true" %}

<!-- PostDocs -->
{% include list.html data="members" component="portrait" filter="role =~ /postdoc/ and alumni != true and visiting != true" %}

<!-- Clinical Research Coordinator -->
{% include list.html data="members" component="portrait" filter="role =~ /clinical-research-coordinator/ and alumni != true and visiting != true" %}

<!-- Software Engineers -->
{% include list.html data="members" component="portrait" filter="role =~ /software-engineer/ and alumni != true and visiting != true" %}

<!-- PhD Students -->
{% include list.html data="members" component="portrait" filter="role =~ /phd/ and alumni != true and dnf != true and visiting != true" %}

<!-- MS Students -->
{% include list.html data="members" component="portrait" filter="role =~ /masters/ and alumni != true and dnf != true and visiting != true" %}

<!-- Undergrad Student -->
{% include list.html data="members" component="portrait" filter="role =~ /undergrad/ and alumni != true and dnf != true and visiting != true" %}

<!-- Visiting Visiting Scholar/Staff/Students -->
{% include section.html size="wide" %}
## Visiting Scholar/Staff/Students
{:.center}

<!-- Visiting Scholars -->
{% include list.html data="members" component="portrait" filter="role =~ /visiting-scholar/ and visiting == true and alumni != true and dnf != true" %}

<!-- Visiting Staff -->
{% include list.html data="members" component="portrait" filter="role =~ /research-scientist|postdoc|clinical-research-coordinator|software-engineer/ and visiting == true and alumni != true and dnf != true" %}

<!-- Visiting PhD Students -->
{% include list.html data="members" component="portrait" filter="role =~ /phd/ and visiting == true and alumni != true and dnf != true" %}

<!-- Visiting MS Students -->
{% include list.html data="members" component="portrait" filter="role =~ /masters|ms-student/ and visiting == true and alumni != true and dnf != true" %}

<!-- Visiting Undergrad Students -->
{% include list.html data="members" component="portrait" filter="role =~ /undergrad/ and visiting == true and alumni != true and dnf != true" %}

<!-- Alumni -->
{% include section.html size="wide" %}
## Alumni
{:.center}

<!-- Alumni: Staff -->
{% include portrait.html name="Rahul Islam (PostDoc, 2026)<br>- Entrepreneurial Fellow, Northwestern" image="images/members/postdocs/alumni/rahul-islam.png" style="small" %}

{% include portrait.html name="Vaibhav Malhotra (MS, GT Robotics, 2023; Software Engineer, 2024)<br>- Amazon" image="images/members/engineer/alumni/vaibhav-malhotra.webp" style="small" %}

{% include portrait.html name="Barun Das (MS, GT CS, 2023; Software Engineer, 2024)<br>- Autodesk" image="images/members/engineer/alumni/barun-das.jpg" style="small" %}

<!-- Alumni: PhD -->
{% include portrait.html name="Chaitra Hedge (Ph.D., GT ECE, 2023)<br>- Senior Data Scientist, Walmart" image="images/members/phd-students/alumni/chaitra-hedge.jpeg" style="small"%}

<!-- Alumni: MS -->
{% include portrait.html name="Sivesh Kannan (MS, GT CS, 2026)<br>- Ph.D. in ECE, GT" image="images/members/ms-students/alumni/sivesh-kannan.png" style="small" %}

{% include portrait.html name="Xiaofan Mu (MS, Emory CS, 2025)<br>- TBD" image="images/members/ms-students/alumni/xiaofan-mu.png" style="small" %}

{% include portrait.html name="Dharini Raghavan (MS, GT ECE, 2025)<br>- Ph.D in ECE, GT" image="images/members/ms-students/alumni/dharini-raghavan.JPG" style="small" %}

{% include portrait.html name="Scarlett Duan (MS, Emory CS, 2024)<br>- Google" image="images/members/ms-students/alumni/scarlett-duan.JPG" style="small" %}

{% include portrait.html name="Arvind Ramesh (MS, GT ECE, 2024)<br>- Qualcomm" image="images/members/ms-students/alumni/arvind-ramesh.jpg" style="small" %}

{% include portrait.html name="Ketan Anand (MS, GT ECE, 2024)<br>- Nvidia" image="images/members/ms-students/alumni/ketan-anand.JPG" style="small" %}

<!-- Alumni: BS -->
{% include portrait.html name="Yumeng Tan (BS, QQS and Biology Emory 2025)<br>- MS in Biomedical informatics, Harvard Medical School" image="images/members/undergrads/alumni/yumeng-tan.jpg" style="small" %}

{% include portrait.html name="Bonwoo Koo (BS, KAIST ISyE; GT ISyE exchange 2025)<br>- MS in CS, KAIST" image="images/members/undergrads/alumni/bonwoo-koo.jpg" style="small" %}

{% include portrait.html name="Rory Wu (BS, Emory Math and Biology, 2025)<br>- Ph.D in BME, Duke" image="images/members/undergrads/alumni/rory-wu.jpg" style="small" %}

{% include portrait.html name="Claire Bae (BS, Emory CS, 2025)<br>- TBD" image="images/members/undergrads/alumni/claire-bae.png" style="small" %}

{% include portrait.html name="Iris Zheng (BS, Emory CS, 2025)<br>- TBD" image="images/members/undergrads/alumni/iris-zheng.jpeg" style="small" %}

{% include portrait.html name="Zikang Leng (BS, Gatech CS, 2024)<br>- Ph.D in CS, GT" image="images/members/undergrads/alumni/zikang-leng.png" style="small" %}

{% include portrait.html name="Matthew Ortega (BS, Emory Physics and Math, 2024)<br>- Tandem" image="images/members/undergrads/alumni/matthew-ortega.jpg" style="small" %}

{% include portrait.html name="N. Jabin Gong (BS, Gatech CS, 2023)<br>- School of Medicine, Stony Brook" image="images/members/undergrads/alumni/jabin_pic.png" style="small" %}
<!-- {% include portrait.html name="N. Jabin gong (BS, Gatech CS, 2023)" lookup="jabin-gong" image="images/members/jabin_pic.png" style="small" %} -->

<!-- Social Photo -->
{% include section.html size="wide"%}

## Team Photo
{:.center}

{% capture content %}

<!-- NeurIPS -->
{% include figure.html image="images/conferences/neurips_2026/IMG_2249.jpeg" width="100%" %}
{% include figure.html image="images/conferences/neurips_2026/IMG_1411.jpg" width="100%" %}

<!-- Fall 2026 Lab Dinner -->
{% include figure.html image="images/socials/dinner-2026.12.04.jpeg" width="100%" %}

<!-- AMIA 2026 -->
{% include figure.html image="images/conferences/amia_2026/de9ea2cb-e9ce-4eaf-a4dd-ea442167c3d6.JPG" width="60%" %}
{% include figure.html image="images/conferences/amia_2026/Image.jpeg" width="100%" %}
{% include figure.html image="images/conferences/amia_2026/IMG_5790.JPEG" width="100%" %}
{% include figure.html image="images/conferences/amia_2026/IMG_6365.JPEG" width="100%" %}
{% include figure.html image="images/conferences/amia_2026/IMG_8200.png" width="80%" %}
{% include figure.html image="images/conferences/amia_2026/IMG_8877.JPG" width="60%" %}
{% include figure.html image="images/conferences/amia_2026/IMG_8922.JPG" width="60%" %}
{% include figure.html image="images/conferences/amia_2026/WhatsApp Image 2026-11-09 at 07.41.36.jpeg" width="60%" %}


<!-- SCRI 2026 -->
{% include figure.html image="images/conferences/scri_2026/40446E70-F860-4520-9CAD-1A56AFD6ACAC.png" width="60%" %}
{% include figure.html image="images/conferences/scri_2026/IMG_4696.png" width="100%" %}
{% include figure.html image="images/conferences/scri_2026/IMG_9105 (1).png" width="100%" %}

<!-- MLSP 2026 -->
{% include figure.html image="images/conferences/mlsp_2026/mlsp2026.jpg" width="100%" %}

<!-- TCFD 2026 -->
{% include figure.html image="images/conferences/tcfd_2026/JW207936-scaled.jpg" width="100%" %}

<!-- IH 2026 -->
{% include figure.html image="images/conferences/ih_2026/image0.jpeg" width="87%" %}

<!-- GCMAS 2026 -->
{% include figure.html image="images/conferences/gcmas_2026/image034.png" width="100%" %}
{% include figure.html image="images/conferences/gcmas_2026/image062.png" width="100%" %}
{% include figure.html image="images/conferences/gcmas_2026/IMG_7819.JPG" width="100%" %}
{% include figure.html image="images/conferences/gcmas_2026/IMG_7885.JPG" width="100%" %}
{% include figure.html image="images/conferences/gcmas_2026/IMG_7895.JPG" width="60%" %}

<!-- Spring 2026 Lab Social - Bowling -->
{% include figure.html image="images/socials/spring2026-bowling/IMG_7703.JPG" width="100%" %}
{% include figure.html image="images/socials/spring2026-bowling/IMG_8076.jpeg" width="100%" %}

<!-- Fall 2025 Lab Dinner -->
{% include figure.html image="images/socials/dinner-2025.12.jpg" width="100%" %}

<!-- SfN 2025-->
{% include figure.html image="images/conferences/sfn_2025/Image from iOS.jpg" width="100%" %}

<!-- AMIA 2025-->
{% include figure.html image="images/conferences/amia_2025/PXL_20251118_213232052.RAW-01.COVER.jpg" width="100%" %}
{% include figure.html image="images/conferences/amia_2025/IMG_6374.jpg" width="100%" %}
{% include figure.html image="images/conferences/amia_2025/IMG_6463.jpg" width="60%" %}
{% include figure.html image="images/conferences/amia_2025/IMG_6502.jpg" width="60%" %}
{% include figure.html image="images/conferences/amia_2025/IMG_6505.jpg" width="100%" %}

<!-- BMI AWARD 2024 -->
![image]({{ "/images/awards/BMI Award - 2025/Xiaofan.JPEG" | relative_url }})

![image]({{ "/images/awards/BMI Award - 2025/Iris.JPEG" | relative_url }})

![image]({{ "/images/awards/Emory Honors Ceremony 2025/IMG_3500.png" | relative_url }})

![image]({{ "/images/socials/lunch-2025.04.26.png" | relative_url }})

![image]({{ "/images/conferences/asnr_2025/IMG_3418.PNG" | relative_url }})

![image]({{ "/images/awards/Dharini_MIT_Hacking_Medicine/IMG_2420.jpg" | relative_url }})

![image]({{ "/images/awards/Dharini_MIT_Hacking_Medicine/IMG_2416.jpg" | relative_url }})

![image]({{ "/images/conferences/shepherd_2025/IMG_2778.png" | relative_url }})

![image]({{ "/images/awards/Xiaofan_Mu_3MT/IMG_0162.jpg" | relative_url }})

![image]({{ "/images/awards/Xiaofan_Mu_3MT/IMG_0161.jpg" | relative_url }})

![image]({{ "/images/socials/BMI winter party 2024/IMG_1907.jpg" | relative_url }})

![image]({{ "/images/socials/BMI winter party 2024/IMG_1904.jpg" | relative_url }})

![image]({{ "/images/socials/dinner-2024.11.23-2.jpg" | relative_url }})

![image]({{ "/images/socials/dinner-2024.11.23-3.jpg" | relative_url }})
<!-- ![image]({{ "/images/socials/dinner-2024.11.23.png" | relative_url }}) -->

![image]({{ "/images/socials/IMG_7594.jpg" | relative_url }})

![image]({{ "/images/conferences/ml_gt_student_2024/IMG_1048.jpg" | relative_url }})

![image]({{ "/images/conferences/ml_gt_student_2024/IMG_0162.jpg" | relative_url }})

![image]({{ "/images/conferences/ml_gt_student_2024/IMG_0159.jpg" | relative_url }})

![image]({{ "/images/conferences/gcmas_2024/Kwon_talk_gait.jpg" | relative_url }})

![image]({{ "/images/conferences/gcmas_2024/Kwon_talk_mci.jpg" | relative_url }})

![image]({{ "/images/conferences/gcmas_2024/timothy_poster_blurred.png" | relative_url }})

![image]({{ "/images/socials/dinner-chaitra-graduation.JPG" | relative_url }})

![image]({{ "/images/conferences/bme_star_ai_2024/53693373672_5acd1f959e_c.jpg" | relative_url }})

![image]({{ "/images/conferences/bme_star_ai_2024/53694258571_3d83f7c4a9_c.jpg" | relative_url }})

![image]({{ "/images/conferences/bme_star_ai_2024/53694258641_4edeb3588e_c.jpg" | relative_url }})

![image]({{ "/images/conferences/bme_star_ai_2024/53694472138_acf377f367_c.jpg" | relative_url }})

![image]({{ "/images/outreach/bmi_outreach/image.png" | relative_url }})

![image]({{ "/images/socials/dinner-2024.04.19-1.jpg" | relative_url }})

![image]({{ "/images/socials/dinner-2024.04.19-2.jpg" | relative_url }})

<!-- ![image]({{ "/images/conferences/bme_star_ai_2024/arya_lauhitya.jpeg" | relative_url }}) -->
![image]({{ "/images/conferences/bme_star_ai_2024/arya_lauhitya-blur.png" | relative_url }})

<!-- ![image]({{ "/images/conferences/bme_star_ai_2024/ketan_shoibolina.jpg" | relative_url }}) -->
![image]({{ "/images/conferences/bme_star_ai_2024/ketan_shoibolina-blur.png" | relative_url }})

<!-- ![image]({{ "/images/conferences/bme_star_ai_2024/scarlett.png" | relative_url }}) -->
![image]({{ "/images/conferences/bme_star_ai_2024/scarlett-blur.png" | relative_url }})

![image]({{ "/images/awards/provost_award/zikang-provost-with-thomas.png" | relative_url }})

![image]({{ "/images/awards/provost_award/zikang-provost-award.JPG" | relative_url }})

![image]({{ "/images/awards/Zekang-iswc-2023.JPG" | relative_url }})

![image]({{ "/images/socials/dinner-2023.12.06.jpeg" | relative_url }})

![image]({{ "/images/socials/BMI_party-2023.12.07/decoration-wall.jpg" | relative_url }})

![image]({{ "/images/socials/CEP-2023.12.08/lunch.png" | relative_url }})

![image]({{ "/images/socials/BMI_party-2023.12.07/soheil-sepideh.jpg" | relative_url }})

![image]({{ "/images/socials/CEP-2023.12.08/cep-board.png" | relative_url }})

![image]({{ "/images/socials/BMI_party-2023.12.07/tv.jpg" | relative_url }})
{% endcapture %}
{% include grid.html content=content %}
