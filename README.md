# Auseum

**A museum-guide management system for a London tour-guide team, built with Grok.**

[Website: auseum.org](https://auseum.org)

[中文说明见下方 / Chinese version below](#中文说明)

---

## About me

I'm Zhong Zhuang, a London-based Chinese-language tour guide with more than 10 years of experience. I run a guided tour team that offers group-join (散拼) tours at the British Museum and coach tours around the UK, and I coordinate itineraries for Chinese tour groups visiting the UK together with their tour operators.

I'm not a professional programmer, and I'm new to GitHub.

## The problem

Running a tour-guide business involves a lot of small, connected pieces of admin: orders from different tour operators, group-join sessions that combine several bookings on the same date, assigning guides to sessions and working out their fees, keeping track of museum tickets (including spare tickets), and preparing invoices and settlements. Managing this across chat messages and spreadsheets is slow and easy to get wrong.

## What Auseum does

Auseum brings that day-to-day work into one system:

- **Orders**: record and manage bookings from tour operators and guests.
- **Group-join sessions (散拼)**: organise open group-join tours by date and session, and bring together parties booked for the same session.
- **Guide assignment and fees**: assign guides to sessions and track how guides are paid.
- **Museum ticket tracking, including spare tickets**: keep track of which sessions have tickets, and which spare tickets are available.
- **Invoices and settlements**: prepare invoices and periodic settlement statements.
- **Token-based API**: an API with token access for connecting Auseum with other tools.
- **Mobile-friendly for guides**: designed to be comfortable to use on a phone for guides who are out working.

## How it was built

I built Auseum with Grok tools, mainly **Grok Build** and **Grok Bot**, without being a programmer myself. I described how my business works and what I needed, reviewed the designs and the results, and kept improving it step by step.

Auseum now runs my real, day-to-day business. I also use a team of **Grok Bot** agents to help run operations such as ticket booking, order entry, accounting and media work.

## Screenshots

> All data shown in these screenshots is example data. / 以下截图中的数据均为示例数据。

**Session overview: today's and registered group-join sessions at a glance. / 场次概览：今日场次和已登记场次一目了然。**

<img src="screenshots/01-walk-session-overview.png" alt="Session overview: today's and registered group-join sessions at a glance." width="100%">

**Session detail: a group-join session with its guest groups from different tour operators. / 散拼场次详情：一场散拼里来自不同组团社的各组客人。**

<img src="screenshots/02-walk-session-detail.png" alt="Session detail: a group-join session with its guest groups from different tour operators." width="100%">

**Ticket management: museum ticket records and allocation to sessions. / 门票管理：博物馆门票记录与分配到场次。**

<img src="screenshots/03-ticket-management.png" alt="Ticket management: museum ticket records and allocation to sessions." width="100%">

**Statistics and settlement (amounts masked). / 统计结算（金额已遮盖）。**

<img src="screenshots/04-stats-settlement.png" alt="Statistics and settlement (amounts masked)." width="100%">

**Mobile guide check-in (QR scan). / 讲解员手机端扫码签到。**

<img src="screenshots/05-mobile-guide-checkin.png" alt="Mobile guide check-in" width="300">

---

## 中文说明

# Auseum

**面向伦敦讲解团队的博物馆讲解管理系统，使用 Grok 制作。**

[网站：auseum.org](https://auseum.org)

### 关于我

我是庄重（Zhong Zhuang），在伦敦做中文讲解，有十多年讲解经验。我带一个讲解团队，提供大英博物馆散拼讲解和英国各地的随车讲解，也负责和组团社对接，为来英国的中国旅行团安排行程。

我不是专业程序员，对 GitHub 也还不熟悉。

### 要解决的问题

讲解业务的日常管理由许多互相关联的小事组成：来自不同组团社的订单、同一天把几笔预订合在一起的散拼场次、给场次安排讲解员并计算讲解费、跟踪博物馆门票（包括备用票），以及开具发票和结算。以前靠聊天记录和表格来管理，既慢又容易出错。

### Auseum 能做什么

Auseum 把这些日常工作集中到一个系统里：

- **订单**：录入和管理来自组团社和客人的预订。
- **散拼场次**：按日期和场次组织散拼讲解，把同一场次的几组客人合在一起。
- **讲解员安排与讲解费**：给场次安排讲解员，并记录讲解员的计酬。
- **博物馆门票跟踪（含备用票）**：记录各场次的门票情况，以及可用的备用票。
- **发票与结算**：生成发票和定期的结算单。
- **带令牌的 API**：提供令牌访问的 API，方便 Auseum 和其他工具对接。
- **适合讲解员手机使用**：界面设计方便讲解员在外工作时用手机操作。

### 怎么做出来的

我用 Grok 工具（主要是 **Grok Build** 和 **Grok Bot**）做出了 Auseum，自己并不是程序员。我把自己业务的运作方式和需求讲清楚，审看设计和结果，一步一步改进。

现在 Auseum 每天都在支撑我真实的业务运转。我还用一组 **Grok Bot** 智能体协助处理订票、录单、财务和媒体等工作。

### 截图

> 以下截图中的数据均为示例数据。 / All data shown in these screenshots is example data.

**Session overview: today's and registered group-join sessions at a glance. / 场次概览：今日场次和已登记场次一目了然。**

<img src="screenshots/01-walk-session-overview.png" alt="Session overview: today's and registered group-join sessions at a glance." width="100%">

**Session detail: a group-join session with its guest groups from different tour operators. / 散拼场次详情：一场散拼里来自不同组团社的各组客人。**

<img src="screenshots/02-walk-session-detail.png" alt="Session detail: a group-join session with its guest groups from different tour operators." width="100%">

**Ticket management: museum ticket records and allocation to sessions. / 门票管理：博物馆门票记录与分配到场次。**

<img src="screenshots/03-ticket-management.png" alt="Ticket management: museum ticket records and allocation to sessions." width="100%">

**Statistics and settlement (amounts masked). / 统计结算（金额已遮盖）。**

<img src="screenshots/04-stats-settlement.png" alt="Statistics and settlement (amounts masked)." width="100%">

**Mobile guide check-in (QR scan). / 讲解员手机端扫码签到。**

<img src="screenshots/05-mobile-guide-checkin.png" alt="Mobile guide check-in" width="300">
