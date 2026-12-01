---
title: "Right method for right data"
date: 2020-10-25
lastmod: 2020-11-01
author: "Mahyar Masoudi"
tags: ["Spatial Autocorrelation", "Spatial Analysis", "Spatial Regression", "Spatial Data", "Spatial Statistics"]
---

When conducting research into urban ecological problems, the data we collect almost always has a space component. Take, for example, the data on the potential of individual trees to remove air pollution or cool down the environment; any tree (data point) in the dataset will have a distinct location in space, which can precisely be defined in mathematical terms. Such data is termed as #spatial_data.

Spatial data often times violate the fundamental assumptions of conventional statistical tests (e.g. Pearson correlation, ordinary least squares). One of the vital assumptions of parametric tests that is more likely to be violated by spatial data is independence among samples, a condition that is manifested in significant #spatial_autocorrelation diagnosed using tests, including Moran's I. Applying the conventional parametric tests on data that is in violation of the independence assumption will result in spurious, unreliable results. Yet, you will be surprised to know just how many studies overlook this seemingly obvious fact! Good news is that several alternatives have so far been suggested to solve the said problem! Under such scenarios, it is advised to switch to techniques broadly termed as #spatial_analysis and #spatial_statistics, which are capable of handling the space component in the data. While there are loads of materials out there that are wonderful, two online sources that I particularly liked and learnt a lot from were [GeoDa Software](https://www.youtube.com/user/GeoDaCenter/videos) and [Burkey Academy](https://www.youtube.com/channel/UCVjJYEZwPr-Q1yqyQsELC3g) YouTube channels that I thought to share them with you here. Hope you too will find them useful!
