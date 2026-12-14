
---
layout: project
title: Wind Turbine Blade Design
description: Aerodynamic design, structural analysis, and experimental testing of wind turbine blades
technologies: [Aerodynamic Design, Structural Analysis, 3D Printing, Wind Tunnel Testing, LabVIEW]
image: assets/images/Blade_Design.jpg
---

As part of MAE 4272, I worked with a team to design, manufacture, and experimentally evaluate a set of small-scale wind turbine blades. The objective was to maximize power generation under varying wind conditions, with a particular focus on a design wind speed of 5 m/s. Using a Weibull distribution to characterize the expected wind conditions, we selected a target rotational speed of 1,880 RPM and designed a 6-inch blade around a NACA 4412 airfoil. The design incorporated blade taper, twist, and camber to improve aerodynamic performance while satisfying geometric, material, and equipment constraints.

## Design Process

The design process involved evaluating airfoil performance, calculating the blade's pitch distribution, and assessing structural limitations before manufacturing. We selected an angle of attack of approximately 8° based on the lift-to-drag characteristics of the NACA 4412 airfoil. Using the expected variation in relative wind velocity along the blade span, I calculated the required pitch angles at 20 radial stations to maintain a consistent angle of attack. We also evaluated the expected torque and root bending stress to ensure the printed blades could withstand anticipated operating loads. The final blades were manufactured using 3D printing in Accura 25 material.

<div class="image-row">
  <img src="{{ 'assets/images/Blade_Design_.jpg' | relative_url }}" alt="Wind turbine blade CAD model">
</div>

## Experimental Testing

To evaluate performance, we tested the turbine in a wind tunnel at wind speeds of 3, 4, and 5 m/s. Using LabVIEW, we recorded rotational speed, wind speed, and magnetic particle brake current across multiple operating points. Brake current was converted into torque using the established calibration, and mechanical shaft power was calculated as the product of torque and angular velocity. The resulting power curves allowed us to compare performance across wind speeds and evaluate how closely the experimental operating point matched our original design target.

The turbine achieved a maximum measured power output of **0.41 W at 1,550 RPM and 5 m/s**, approximately 73% of the theoretical maximum power estimated for the design.

<div class="image-row">
  <img src="{{ 'assets/images/Blade_Testing.png' | relative_url }}" alt="Wind turbine wind tunnel testing">
  <img src="{{ 'assets/images/Power_Curves.png' | relative_url }}" alt="Experimental power curves at different wind speeds">
</div>

## My Contribution

My primary responsibility was the aerodynamic and structural design of the turbine blades. I selected the operating conditions, including design wind speed, target tip speed ratio, and blade radius, and made the key geometric design decisions regarding airfoil selection, chord taper, and blade twist. I calculated the pitch angles at 20 radial stations along the blade span and provided the resulting design parameters to a teammate who developed the CAD model. I also performed structural calculations to evaluate maximum torque and root bending stress, verifying that the blade design satisfied the material and experimental equipment requirements.

This project gave me hands-on experience translating aerodynamic theory into practical design specifications and balancing performance objectives with manufacturing and structural constraints. It also highlighted the importance of considering experimental limitations when designing engineering systems.



