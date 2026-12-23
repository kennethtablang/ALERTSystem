# ALERT

## Alaminos City Emergency Response Technology — Pangasinan-Wide Edition

### Software Requirements Specification (SRS)

**Document Version:** 1.1\
**Status:** Initial Requirements Baseline / For Stakeholder Validation\
**Prepared:** 23 December 2026\
**Target Platform:** Web-based, centralized province-wide platform covering Pangasinan\
**Primary Technology:** ASP.NET Core Web API, React with TypeScript,
Microsoft SQL Server

------------------------------------------------------------------------

## Document Control

  -----------------------------------------------------------------------
  Field                               Description
  ----------------------------------- -----------------------------------
  Project name                        ALERT -- Alaminos City Emergency
                                      Response Technology (Pangasinan-wide monitoring scope)

  Document type                       Software Requirements Specification

  Version                             1.0

  Intended readers                    Alaminos City LGU, CDRRMO, barangay
                                      officials, emergency responders,
                                      project team, system administrators

  Approval authority                  To be designated by the Alaminos
                                      City LGU

  Requirements status                 Proposed; subject to validation
                                      with authorized stakeholders and
                                      data providers
  -----------------------------------------------------------------------

### Revision History

  -----------------------------------------------------------------------
  Version                 Date                    Description
  ----------------------- ----------------------- -----------------------
  1.0                     23 December 2026        Initial SRS baseline
                                                  based on the agreed
                                                  system direction
  1.1                     23 December 2026        Expanded geographic scope
                                                  to entire Pangasinan; added
                                                  public-data-only river
                                                  monitoring, rainfall-based
                                                  river-level prediction,
                                                  typhoon-track analysis, and
                                                  hydrological risk requirements

  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 1. Introduction

## 1.1 Purpose

This Software Requirements Specification (SRS) defines the functional
and non-functional requirements for ALERT (Alaminos City Emergency
Response Technology).

ALERT is a centralized disaster monitoring, risk-awareness,
early-warning notification, and emergency response coordination platform
intended to support the Alaminos City Disaster Risk Reduction and
Management Office (CDRRMO), barangay officials, emergency responders,
and the general public.

The system will collect and consolidate disaster-related information
from authorized external data providers and approved local sources. It
will process this information, display relevant conditions through
geographic and operational dashboards, assess configured hazard
indicators, and distribute notifications to appropriate recipients.

This document establishes the initial requirements baseline for system
analysis, design, development, testing, deployment, and stakeholder
acceptance.

## 1.2 Scope

ALERT will provide a centralized platform for monitoring and coordinating
information relating to natural hazards and calamities across the entire
Province of Pangasinan. Alaminos City remains the project origin and an
important operational area, but the geographic monitoring boundary is
province-wide. Initial priority locations include Bolinao, Anda, Bani,
Sual, Mabini, Alaminos City, and nearby municipalities. The system shall
be designed to include all cities and municipalities in Pangasinan.

The intended coverage includes, subject to data availability and
validation:

-   Tropical cyclones, severe weather, rainfall, and strong winds.
-   Flooding and flash-flood risk.
-   Storm surge and coastal hazards.
-   Earthquakes and tsunami advisories.
-   Volcanic activity advisories where relevant to the city.
-   Rain-induced landslides and other geological hazards.
-   Fire and wildfire detections where reliable data is available.
-   Other natural hazards approved for inclusion by the CDRRMO.

The platform will support:

1.  Province-wide geographic and watershed monitoring.
2.  External data-source integration.
3.  Weather, typhoon, rainfall, river, and other hazard monitoring.
4.  Municipality-, city-, barangay-, river-, and watershed-level geographic visualization.
5.  Hazard event and risk assessment management.
6.  Rainfall-based river water-level and flood-risk estimation.
7.  Automated notifications based on configured rules and trusted source
    advisories.
8.  Citizen and barangay incident reporting.
9.  Emergency response coordination.
10. Evacuation-center and resource information management.
11. Historical records, reporting, and audit trails.
12. Role-based access for operational personnel and the public.

ALERT is an information and coordination platform. It does not replace
official government warning authorities, emergency hotlines, command
structures, professional judgment, or legally authorized evacuation and
response decisions.

## 1.3 Intended Audience

This document is intended for:

-   Alaminos City LGU representatives and project sponsors.
-   City Disaster Risk Reduction and Management Office personnel.
-   Barangay officials and designated barangay disaster personnel.
-   Emergency responders and response-team coordinators.
-   System administrators and technical support personnel.
-   Software architects, developers, testers, and database
    administrators.
-   Representatives of agencies or organizations providing data.

## 1.4 Definitions and Acronyms

  -----------------------------------------------------------------------
  Term                                Definition
  ----------------------------------- -----------------------------------
  ALERT                               Alaminos City Emergency Response
                                      Technology

  CDRRMO                              City Disaster Risk Reduction and
                                      Management Office

  LGU                                 Local Government Unit

  API                                 Application Programming Interface

  GIS                                 Geographic Information System

  IoT                                 Internet of Things

  SRS                                 Software Requirements Specification

  Hazard                              A potentially damaging natural
                                      event or phenomenon

  Hazard event                        A recorded or detected occurrence
                                      of a hazard

  Observation                         A measurement, report, or data item
                                      received from a provider or sensor

  Risk assessment                     A system-generated evaluation based
                                      on configured indicators, exposure,
                                      and available data

  Official advisory                   A warning, bulletin, or statement
                                      issued by an authorized agency

  Internal alert                      A notification generated by ALERT
                                      from configured rules or
                                      operational events

  Barangay                            The local administrative area used
                                      for location-based monitoring and
                                      coordination

  Stale data                          Data that has exceeded its
                                      configured freshness threshold

  Acknowledgment                      A recorded indication that a user
                                      has received or reviewed an alert
                                      or assignment
  -----------------------------------------------------------------------

## 1.5 References

The following are candidate authoritative sources and reference
organizations. Specific data services, access rights, formats, and
permitted uses must be confirmed before implementation.

-   PAGASA: https://www.pagasa.dost.gov.ph/
-   PHIVOLCS: https://www.phivolcs.dost.gov.ph/
-   Mines and Geosciences Bureau: https://mgb.gov.ph/
-   GeoRiskPH: https://www.georisk.gov.ph/
-   NDRRMC: https://ndrrmc.gov.ph/
-   HazardHunterPH: https://hazardhunter.georisk.gov.ph/
-   Open-Meteo: https://open-meteo.com/
-   NASA FIRMS: https://firms.modaps.eosdis.nasa.gov/
-   Global Disaster Alert and Coordination System:
    https://www.gdacs.org/

These references do not imply that every source provides a public API or
that unrestricted automated access is permitted.

------------------------------------------------------------------------

# 2. Overall Description

## 2.1 Product Perspective

ALERT will be a centralized web-based system accessible through
supported desktop and mobile browsers.

The system will consist of:

-   A React and TypeScript frontend.
-   An ASP.NET Core Web API backend.
-   Background worker processes for scheduled data retrieval and
    processing.
-   A Microsoft SQL Server database.
-   A real-time communication service using SignalR.
-   External data connectors for authorized providers.
-   Notification integrations for SMS, email, push notifications, and
    in-app alerts.
-   A geographic visualization component.

The backend will follow a modular monolith architecture initially.
Application modules will have defined boundaries and interfaces so that
selected workers or services can be separated later if operational scale
requires it.

## 2.2 System Context

ALERT will interact with the following entities:

  -----------------------------------------------------------------------
  External or internal entity         Interaction
  ----------------------------------- -----------------------------------
  PAGASA                              Weather observations, forecasts,
                                      and official weather advisories
                                      where access is authorized

  PHIVOLCS                            Earthquake, volcano, and
                                      tsunami-related information where
                                      available

  MGB                                 Geological and susceptibility
                                      datasets

  GeoRiskPH                           Authorized geospatial hazard and
                                      exposure information

  NDRRMC                              National situation reports and
                                      disaster-related advisories where
                                      available

  Other approved providers            Supplemental weather, satellite,
                                      fire, and disaster information

  Public monitoring stations          Available rainfall, river-stage,
                                      and streamflow observations

  CDRRMO                              Monitoring, assessment,
                                      coordination, and authorized
                                      operational actions

  Barangay officials                  Local reports, acknowledgments, and
                                      coordination

  Emergency responders                Assignments, status updates, and
                                      incident reports

  General public                      Public information, notifications,
                                      and incident submissions
  -----------------------------------------------------------------------

## 2.3 User Classes and Roles

The system shall support role-based access control. A user may be
assigned one or more roles, subject to approval and access policies.

### 2.3.1 System Administrator

Responsible for system configuration and technical administration.

Typical permissions:

-   Manage user accounts and role assignments.
-   Configure system settings.
-   Manage data-source configurations.
-   View connector health and synchronization logs.
-   Configure notification providers.
-   Review system audit logs.
-   Manage reference data and access policies.

### 2.3.2 CDRRMO Administrator

Responsible for city-wide operational oversight.

Typical permissions:

-   View all city-wide hazard and incident information.
-   Review risk assessments and official advisories.
-   Configure or approve operational alert policies according to
    delegated authority.
-   Manage incident coordination.
-   Assign response teams.
-   Manage evacuation centers and resources.
-   Generate operational reports.
-   Review barangay-level status.

### 2.3.3 CDRRMO Monitoring Personnel

Responsible for monitoring incoming information and operational
conditions.

Typical permissions:

-   View city-wide monitoring dashboards.
-   Review external observations.
-   View detected hazard events.
-   Review risk assessments.
-   Monitor alert delivery.
-   Record operational notes.
-   Escalate events to authorized personnel.

### 2.3.4 Barangay Official

Access shall be restricted to the assigned barangay unless broader
access is explicitly granted.

Typical permissions:

-   View relevant barangay warnings and hazard information.
-   Submit local incident reports.
-   Submit verified local observations.
-   Acknowledge alerts.
-   View evacuation-center information.
-   Update authorized barangay preparedness information.
-   Monitor assigned incidents.

### 2.3.5 Emergency Responder

Typical permissions:

-   View assigned incidents.
-   Receive response notifications.
-   View incident location and relevant instructions.
-   Update assignment and response status.
-   Submit field reports and attachments.
-   Report operational constraints and resource needs.

### 2.3.6 Public User

Typical permissions:

-   View public weather and hazard information.
-   View public advisories and active alerts.
-   View designated evacuation-center information.
-   Submit an incident report.
-   Subscribe to available public notifications.
-   View relevant preparedness information.

Public users shall not access confidential operational records, private
personal information, internal notes, or responder-only information.

## 2.4 Operating Environment

The target environment is a centralized province-wide deployment. The
initial operational geography shall include all cities and municipalities
in Pangasinan, with priority monitoring for Bolinao, Anda, Bani, Sual,
Mabini, Alaminos City, and nearby municipalities.

The initial target environment is:

-   Backend: ASP.NET Core Web API on .NET 10.
-   Frontend: React with TypeScript.
-   Database: Microsoft SQL Server.
-   Data access: Entity Framework Core.
-   Real-time communication: ASP.NET Core SignalR.
-   Background execution: .NET Worker Services or hosted background
    services.
-   Mapping: Leaflet with an approved map tile provider and geographic
    datasets.
-   API documentation: Swagger / OpenAPI.
-   Hosting: Centralized server or approved cloud infrastructure.
-   Client devices: Desktop computers, laptops, tablets, and supported
    smartphones.
-   Browsers: Current supported versions of Chrome, Edge, Firefox, and
    Safari.

Final hosting, operating system, network, backup, and disaster recovery
specifications shall be confirmed with the LGU.

## 2.5 Design and Implementation Constraints

1.  External provider integration is subject to provider access rules,
    terms, rate limits, and data-sharing agreements.
2.  The system shall not assume that a website is an API merely because
    its content is publicly accessible.
3.  Official advisories shall retain their original source, reference,
    issue time, validity period, and classification.
4.  Internally calculated risk levels shall be clearly distinguished
    from official agency warning levels.
5.  Automated notifications shall not be represented as official
    evacuation orders unless issued through the authorized LGU process.
6.  The system shall account for intermittent connectivity and
    unavailable external providers.
7.  The application shall protect personal information and operationally
    sensitive information.
8.  Geographic boundaries and hazard layers shall be based on approved
    datasets.
9.  Public-facing information shall be designed for clarity and
    accessibility.
10. System configuration and alert thresholds shall be validated by
    qualified CDRRMO personnel and relevant technical authorities.

## 2.6 Assumptions and Dependencies

-   The LGU will designate authorized stakeholders to validate
    operational requirements.
-   The CDRRMO and relevant Pangasinan LGU offices will provide or
    facilitate access to approved operational procedures and available
    historical records.
-   Publicly accessible rainfall, river-level, streamflow, geographic,
    and historical flood datasets may be available for some locations;
    coverage and data quality will vary by provider and station.
-   Where no live river-level observation exists, ALERT may calculate a
    model-based estimate only when adequate public rainfall, watershed,
    terrain, river, and calibration data are available.
-   The system will not require privately installed IoT sensors as a
    condition of operation.
-   Barangay boundaries and relevant geographic data can be obtained
    from authoritative sources.
-   External data providers will permit the intended access method or an
    alternative authorized ingestion process can be established.
-   SMS, email, and push notification providers will be selected and
    configured.
-   Internet connectivity and hosting resources will be available for
    the centralized platform.
-   Authorized personnel will define the official approval and
    escalation procedures.
-   The LGU will determine data retention, privacy, and public
    disclosure policies.

------------------------------------------------------------------------

# 3. Functional Requirements

Requirement identifiers shall be retained throughout design,
implementation, testing, and acceptance.

Priority definitions:

-   **Must:** Required for the initial operational release.
-   **Should:** Important, but may be scheduled after the core release.
-   **Could:** Optional enhancement.

## 3.1 Authentication and User Management

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-AUTH-001             The system shall allow  Must
                          authorized users to     
                          sign in using           
                          registered credentials. 

  FR-AUTH-002             The system shall        Must
                          enforce role-based      
                          access control.         

  FR-AUTH-003             The system shall allow  Must
                          administrators to       
                          create, update,         
                          deactivate, and         
                          reactivate user         
                          accounts.               

  FR-AUTH-004             The system shall        Must
                          associate barangay      
                          officials with one or   
                          more authorized         
                          barangays.              

  FR-AUTH-005             The system shall        Must
                          restrict users to data  
                          and actions permitted   
                          by their assigned roles 
                          and geographic scope.   

  FR-AUTH-006             The system shall        Must
                          support secure password 
                          reset and account       
                          recovery procedures.    

  FR-AUTH-007             The system shall record Must
                          security-relevant       
                          account activities.     

  FR-AUTH-008             The system should       Should
                          support multi-factor    
                          authentication for      
                          privileged accounts.    

  FR-AUTH-009             The system should       Should
                          support configurable    
                          session expiration and  
                          account lockout         
                          policies.               
  -----------------------------------------------------------------------

## 3.2 External Data Source Management

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-DATA-001             The system shall        Must
                          maintain a registry of  
                          configured external     
                          data sources.           

  FR-DATA-002             Each source record      Must
                          shall identify its      
                          provider, source type,  
                          access method, enabled  
                          status, and             
                          configuration metadata. 

  FR-DATA-003             The system shall        Must
                          retrieve data through   
                          authorized APIs, feeds, 
                          webhooks, file imports, 
                          or approved manual      
                          ingestion.              

  FR-DATA-004             The system shall        Must
                          validate incoming       
                          payloads before         
                          processing them.        

  FR-DATA-005             The system shall        Must
                          normalize               
                          provider-specific data  
                          into common ALERT data  
                          models.                 

  FR-DATA-006             The system shall        Must
                          preserve source         
                          identifiers and         
                          retrieval timestamps.   

  FR-DATA-007             The system shall retain Should
                          raw provider payloads   
                          where permitted by      
                          source terms and data   
                          retention policies.     

  FR-DATA-008             The system shall        Must
                          prevent duplicate       
                          processing of the same  
                          external event or       
                          observation.            

  FR-DATA-009             The system shall record Must
                          the last successful     
                          synchronization for     
                          each source.            

  FR-DATA-010             The system shall record Must
                          connector failures and  
                          make them visible to    
                          authorized              
                          administrators.         

  FR-DATA-011             The system shall        Must
                          support configurable    
                          polling intervals and   
                          provider-specific rate  
                          limits.                 

  FR-DATA-012             The system shall        Must
                          identify stale or       
                          unavailable data.       

  FR-DATA-013             The system should       Should
                          support manual retry of 
                          failed synchronization  
                          jobs.                   

  FR-DATA-014             The system shall not    Must
                          interpret missing       
                          provider data as a      
                          normal or safe          
                          condition.              
  -----------------------------------------------------------------------

## 3.3 Weather Monitoring

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-WTH-001              The system shall        Must
                          display available       
                          current weather         
                          observations for the    
                          city and relevant       
                          locations.              

  FR-WTH-002              The system shall        Must
                          display available       
                          rainfall information    
                          with units and          
                          observation timestamps. 

  FR-WTH-003              The system shall        Must
                          display available wind  
                          speed and direction.    

  FR-WTH-004              The system shall        Should
                          display available       
                          temperature and         
                          humidity information.   

  FR-WTH-005              The system shall        Must
                          display available       
                          weather forecasts with  
                          their source and        
                          validity period.        

  FR-WTH-006              The system shall        Must
                          display official        
                          tropical cyclone        
                          bulletins when          
                          available through       
                          authorized sources.     

  FR-WTH-007              The system shall        Must
                          distinguish observed    
                          conditions from         
                          forecast conditions.    

  FR-WTH-008              The system shall        Must
                          indicate when weather   
                          information is stale or 
                          unavailable.            

  FR-WTH-009              The system should       Should
                          support historical      
                          weather visualization.  
  -----------------------------------------------------------------------

## 3.4 Hazard and Disaster Monitoring

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-HAZ-001              The system shall        Must
                          maintain configurable   
                          hazard categories.      

  FR-HAZ-002              The system shall ingest Must
                          available earthquake    
                          information from        
                          authorized sources.     

  FR-HAZ-003              The system shall ingest Must
                          available tsunami       
                          advisories from         
                          authorized sources.     

  FR-HAZ-004              The system shall ingest Should
                          available volcanic      
                          activity advisories     
                          where relevant.         

  FR-HAZ-005              The system shall        Must
                          monitor available       
                          flood-related           
                          observations and        
                          indicators.             

  FR-HAZ-006              The system shall        Must
                          display available       
                          landslide               
                          susceptibility          
                          information.            

  FR-HAZ-007              The system shall        Must
                          display available storm 
                          surge and coastal       
                          hazard information.     

  FR-HAZ-008              The system should       Should
                          ingest fire or wildfire 
                          detections from an      
                          approved data source.   

  FR-HAZ-009              The system shall        Must
                          maintain a record of    
                          detected or reported    
                          hazard events.          

  FR-HAZ-010              Each hazard event shall Must
                          include its hazard      
                          type, source, location  
                          or affected area, time  
                          information, and status 
                          where available.        

  FR-HAZ-011              The system shall        Must
                          distinguish confirmed   
                          official events,        
                          provider-reported       
                          events, sensor          
                          observations, and       
                          internally detected     
                          conditions.             

  FR-HAZ-012              The system shall        Must
                          support event updates,  
                          expiration, and         
                          closure.                
  -----------------------------------------------------------------------

## 3.5 Geographic Information and Barangay Monitoring

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-GIS-001              The system shall        Must
                          maintain the official   
                          barangay reference      
                          records for Alaminos    
                          City.                   

  FR-GIS-002              The system shall store  Must
                          or reference approved   
                          barangay boundary       
                          geometries.             

  FR-GIS-003              The system shall        Must
                          display barangay        
                          boundaries on an        
                          interactive map.        

  FR-GIS-004              The system shall        Must
                          display available       
                          hazard susceptibility   
                          layers.                 

  FR-GIS-005              The system shall        Must
                          display active hazard   
                          events and alerts on    
                          the map.                

  FR-GIS-006              The system shall        Must
                          support filtering by    
                          hazard type, date,      
                          status, and barangay.   

  FR-GIS-007              The system shall        Must
                          associate reports and   
                          incidents with          
                          geographic coordinates  
                          and, where possible, a  
                          barangay.               

  FR-GIS-008              The system shall        Should
                          display evacuation      
                          centers and designated  
                          emergency facilities.   

  FR-GIS-009              The system shall        Must
                          identify potentially    
                          affected barangays      
                          using approved spatial  
                          data and configured     
                          assessment rules.       

  FR-GIS-010              The system shall        Must
                          display the source and  
                          update date of          
                          geographic datasets.    
  -----------------------------------------------------------------------

## 3.6 Risk Assessment and Event Correlation

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-RISK-001             The system shall        Must
                          evaluate incoming       
                          observations against    
                          configurable hazard     
                          rules.                  

  FR-RISK-002             The system shall        Must
                          support hazard-specific 
                          assessment rules.       

  FR-RISK-003             The system shall        Must
                          consider relevant       
                          location susceptibility 
                          and exposure            
                          information when        
                          available.              

  FR-RISK-004             The system shall        Must
                          generate an internal    
                          risk assessment for the 
                          applicable geographic   
                          area.                   

  FR-RISK-005             The system shall retain Must
                          the assessment inputs,  
                          rule version,           
                          calculation time, and   
                          resulting               
                          classification.         

  FR-RISK-006             The system shall        Must
                          distinguish internally  
                          calculated risk         
                          classifications from    
                          official agency warning 
                          classifications.        

  FR-RISK-007             The system shall        Must
                          support configurable    
                          thresholds and          
                          assessment parameters.  

  FR-RISK-008             Changes to operational  Must
                          thresholds shall be     
                          restricted to           
                          authorized roles and    
                          audited.                

  FR-RISK-009             The system should       Should
                          support correlation of  
                          multiple observations   
                          associated with one     
                          hazard event.           

  FR-RISK-010             The system shall avoid  Must
                          generating repeated     
                          active events for       
                          duplicate observations. 

  FR-RISK-011             The system shall        Must
                          indicate insufficient,  
                          stale, or conflicting   
                          evidence when it        
                          affects assessment      
                          reliability.            

  FR-RISK-012             The system shall not    Must
                          claim predictive        
                          certainty where the     
                          available data only     
                          supports an indicator   
                          or estimate.            
  -----------------------------------------------------------------------

## 3.7 Alerts and Notifications

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-ALT-001              The system shall        Must
                          maintain an alert       
                          record for each         
                          generated or imported   
                          alert.                  

  FR-ALT-002              The system shall        Must
                          support alerts based on 
                          official source         
                          advisories and approved 
                          internal rules.         

  FR-ALT-003              The system shall        Must
                          associate alerts with   
                          applicable hazard       
                          events and affected     
                          geographic areas.       

  FR-ALT-004              The system shall        Must
                          support configurable    
                          notification channels.  

  FR-ALT-005              The system shall        Must
                          distribute eligible     
                          notifications to users  
                          based on role,          
                          subscription, and       
                          geographic relevance.   

  FR-ALT-006              The system shall        Must
                          support in-app          
                          notifications.          

  FR-ALT-007              The system should       Should
                          support SMS             
                          notifications.          

  FR-ALT-008              The system should       Should
                          support email           
                          notifications.          

  FR-ALT-009              The system should       Should
                          support browser or      
                          mobile push             
                          notifications.          

  FR-ALT-010              The system shall record Must
                          notification attempts   
                          and delivery-provider   
                          responses.              

  FR-ALT-011              The system shall        Must
                          support retries for     
                          transient notification  
                          failures.               

  FR-ALT-012              The system shall        Must
                          prevent duplicate       
                          notification dispatch   
                          for the same alert,     
                          recipient, channel, and 
                          alert version unless an 
                          authorized resend is    
                          requested.              

  FR-ALT-013              The system shall        Must
                          support alert updates,  
                          cancellation,           
                          expiration, and         
                          all-clear messages.     

  FR-ALT-014              The system shall        Must
                          preserve the            
                          originating agency and  
                          original classification 
                          for imported official   
                          advisories.             

  FR-ALT-015              The system shall label  Must
                          internal risk           
                          notifications as        
                          system-generated        
                          assessments.            

  FR-ALT-016              The system shall        Should
                          support configurable    
                          escalation and          
                          acknowledgment          
                          policies.               

  FR-ALT-017              The system shall        Must
                          distinguish an alert    
                          delivery receipt from a 
                          user's acknowledgment.  

  FR-ALT-018              The system shall not    Must
                          automatically issue     
                          legally authoritative   
                          evacuation orders       
                          unless the action is    
                          explicitly authorized   
                          by an approved LGU      
                          policy and workflow.    
  -----------------------------------------------------------------------

### Alert Classification

The following are proposed internal ALERT classifications. They are not
replacements for official PAGASA, PHIVOLCS, NDRRMC, or other agency
classifications.

  -----------------------------------------------------------------------
  Internal level          Suggested label         General system behavior
  ----------------------- ----------------------- -----------------------
  0                       Normal                  Routine monitoring

  1                       Advisory                Display relevant
                                                  information and
                                                  preparedness guidance

  2                       Watch                   Increase monitoring and
                                                  notify designated
                                                  personnel

  3                       Warning                 Distribute configured
                                                  warnings and initiate
                                                  operational readiness
                                                  procedures

  4                       Critical                Trigger urgent
                                                  escalation and response
                                                  coordination workflows
  -----------------------------------------------------------------------

Final thresholds, wording, recipient rules, and escalation procedures
must be approved by the CDRRMO and relevant authorities before
operational use.

## 3.8 Incident Reporting and Management

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-INC-001              The system shall allow  Must
                          authorized users to     
                          create incident         
                          records.                

  FR-INC-002              The public portal       Should
                          should allow residents  
                          to submit incident      
                          reports.                

  FR-INC-003              Incident reports shall  Must
                          support incident type,  
                          description, location,  
                          report time, and        
                          contact details where   
                          required.               

  FR-INC-004              The system shall        Should
                          support photograph and  
                          document attachments    
                          subject to file         
                          restrictions.           

  FR-INC-005              The system shall assign Must
                          a unique incident       
                          reference number.       

  FR-INC-006              The system shall        Must
                          support incident status 
                          tracking.               

  FR-INC-007              The system shall        Must
                          support incident        
                          prioritization by       
                          authorized personnel.   

  FR-INC-008              The system shall allow  Must
                          authorized personnel to 
                          assign response teams.  

  FR-INC-009              The system shall        Must
                          maintain incident       
                          activity and status     
                          history.                

  FR-INC-010              The system shall        Must
                          support duplicate and   
                          unverified report       
                          review.                 

  FR-INC-011              The system shall        Must
                          distinguish             
                          citizen-submitted       
                          reports from verified   
                          operational incidents.  
  -----------------------------------------------------------------------

## 3.9 Emergency Response Coordination

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-RES-001              The system shall        Must
                          maintain responder and  
                          response-team records.  

  FR-RES-002              The system shall allow  Must
                          authorized personnel to 
                          assign responders to    
                          incidents.              

  FR-RES-003              Responders shall be     Must
                          able to view their      
                          assigned incidents.     

  FR-RES-004              Responders shall be     Must
                          able to update          
                          assignment status.      

  FR-RES-005              The system shall record Should
                          dispatch,               
                          acknowledgment,         
                          arrival, and completion 
                          timestamps where        
                          provided.               

  FR-RES-006              The system shall allow  Must
                          responders to submit    
                          field updates and       
                          attachments.            

  FR-RES-007              The system shall        Must
                          maintain a history of   
                          assignments and status  
                          changes.                

  FR-RES-008              The system shall        Must
                          display operational     
                          information only to     
                          authorized users.       
  -----------------------------------------------------------------------

## 3.10 Evacuation Center Management

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-EVC-001              The system shall        Must
                          maintain                
                          evacuation-center       
                          records.                

  FR-EVC-002              Each center shall       Must
                          include its name,       
                          location, capacity,     
                          status, and designated  
                          contact information     
                          where available.        

  FR-EVC-003              Authorized users shall  Must
                          be able to update       
                          center availability.    

  FR-EVC-004              The system should       Should
                          record occupancy or     
                          evacuee counts when     
                          supplied by authorized  
                          personnel.              

  FR-EVC-005              The system shall        Must
                          display approved public 
                          evacuation-center       
                          information.            

  FR-EVC-006              The system shall        Should
                          maintain update history 
                          for center status and   
                          capacity information.   
  -----------------------------------------------------------------------

## 3.11 Resource Management

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-RSC-001              The system shall        Must
                          maintain records of     
                          emergency resources.    

  FR-RSC-002              Resources may include   Must
                          vehicles, equipment,    
                          supplies, and other     
                          approved resource       
                          categories.             

  FR-RSC-003              Authorized users shall  Must
                          be able to update       
                          resource availability   
                          and condition.          

  FR-RSC-004              The system shall        Should
                          associate resource      
                          deployments with        
                          incidents or            
                          operations.             

  FR-RSC-005              The system shall        Should
                          maintain resource       
                          assignment and return   
                          history.                
  -----------------------------------------------------------------------

## 3.12 Dashboards and Reporting

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-DASH-001             The system shall        Must
                          provide a city-wide     
                          operational dashboard   
                          for authorized CDRRMO   
                          users.                  

  FR-DASH-002             The dashboard shall     Must
                          display active alerts,  
                          hazard events, incident 
                          counts, and data-source 
                          health.                 

  FR-DASH-003             The system shall        Must
                          provide a               
                          barangay-level          
                          dashboard with          
                          geographic access       
                          restrictions.           

  FR-DASH-004             The system shall        Must
                          provide a responder     
                          view of assigned        
                          incidents and updates.  

  FR-DASH-005             The system shall        Must
                          provide a public        
                          information view.       

  FR-DASH-006             The system shall        Must
                          provide filters for     
                          date, hazard, location, 
                          and status.             

  FR-DASH-007             The system should       Should
                          provide historical      
                          trend reports.          

  FR-DASH-008             The system should       Should
                          support exporting       
                          approved reports to PDF 
                          or spreadsheet format.  

  FR-DASH-009             The system shall        Must
                          display data-source     
                          timestamps and          
                          freshness indicators.   
  -----------------------------------------------------------------------

## 3.13 Audit and System Monitoring

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-AUD-001              The system shall record Must
                          security-sensitive user 
                          actions.                

  FR-AUD-002              The system shall record Must
                          changes to alert rules  
                          and thresholds.         

  FR-AUD-003              The system shall record Must
                          alert creation, update, 
                          cancellation, and       
                          distribution            
                          activities.             

  FR-AUD-004              The system shall record Must
                          external connector      
                          synchronization         
                          outcomes.               

  FR-AUD-005              The system shall record Must
                          incident assignment and 
                          status changes.         

  FR-AUD-006              Audit records shall     Must
                          include actor or system 
                          identity, action,       
                          timestamp, and relevant 
                          entity reference.       

  FR-AUD-007              Audit records shall be  Must
                          protected from          
                          unauthorized            
                          modification.           

  FR-AUD-008              The system shall        Must
                          provide authorized      
                          administrators with     
                          system health           
                          information.            
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 4. Non-Functional Requirements

## 4.1 Performance

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  NFR-PERF-001                        Under the agreed normal operating
                                      load, 95% of ordinary API read
                                      requests should complete within 2
                                      seconds, excluding external
                                      provider latency and large file
                                      transfers.

  NFR-PERF-002                        Dashboard summaries should be
                                      designed to load within 3 seconds
                                      under the agreed normal operating
                                      load.

  NFR-PERF-003                        The system shall process incoming
                                      provider data asynchronously where
                                      appropriate.

  NFR-PERF-004                        The system shall not block
                                      user-facing requests while waiting
                                      for slow external provider calls.

  NFR-PERF-005                        Performance targets shall be
                                      validated through load testing
                                      using stakeholder-approved
                                      concurrent-user and event-volume
                                      assumptions.
  -----------------------------------------------------------------------

## 4.2 Availability and Reliability

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  NFR-REL-001                         The system shall support continuous
                                      operation and automated background
                                      processing.

  NFR-REL-002                         Temporary failure of one external
                                      provider shall not stop the entire
                                      monitoring platform.

  NFR-REL-003                         Failed background jobs shall be
                                      logged and retried according to
                                      configured retry policies.

  NFR-REL-004                         The system shall identify
                                      unavailable and stale data.

  NFR-REL-005                         The system shall maintain database
                                      backups and a tested restoration
                                      procedure.

  NFR-REL-006                         Recovery Time Objective (RTO) and
                                      Recovery Point Objective (RPO)
                                      shall be agreed with the LGU before
                                      production deployment.

  NFR-REL-007                         Notification failures shall be
                                      visible to authorized personnel and
                                      shall not be silently discarded.
  -----------------------------------------------------------------------

## 4.3 Security

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  NFR-SEC-001                         All production web traffic shall
                                      use HTTPS.

  NFR-SEC-002                         Passwords shall be stored using a
                                      secure, industry-standard password
                                      hashing implementation.

  NFR-SEC-003                         The system shall enforce
                                      authorization on the server for
                                      every protected operation.

  NFR-SEC-004                         API credentials and provider
                                      secrets shall not be stored in
                                      source code or exposed to the
                                      browser.

  NFR-SEC-005                         The system shall validate and
                                      sanitize user-supplied input.

  NFR-SEC-006                         File uploads shall be subject to
                                      file type, size, and security
                                      validation.

  NFR-SEC-007                         Privileged actions shall be
                                      auditable.

  NFR-SEC-008                         Sensitive personal and operational
                                      information shall be accessible
                                      only to authorized users.

  NFR-SEC-009                         The system shall apply secure token
                                      expiration, refresh, revocation,
                                      and storage practices.

  NFR-SEC-010                         The system shall undergo security
                                      testing before production
                                      deployment.
  -----------------------------------------------------------------------

## 4.4 Privacy and Data Protection

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  NFR-PRIV-001                        The system shall collect only
                                      personal information necessary for
                                      its approved functions.

  NFR-PRIV-002                        The system shall define appropriate
                                      purposes and access controls for
                                      personal information.

  NFR-PRIV-003                        Publicly displayed reports shall
                                      not expose private contact details
                                      or sensitive personal information.

  NFR-PRIV-004                        Retention and deletion policies
                                      shall be approved by the LGU and
                                      aligned with applicable Philippine
                                      laws and regulations.

  NFR-PRIV-005                        The system shall support
                                      appropriate access, correction,
                                      retention, and disclosure
                                      procedures as determined by the
                                      LGU.

  NFR-PRIV-006                        Data sharing with external agencies
                                      and service providers shall be
                                      governed by approved agreements and
                                      policies.
  -----------------------------------------------------------------------

## 4.5 Usability and Accessibility

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  NFR-USE-001                         The user interface shall be
                                      responsive across supported
                                      desktop, tablet, and mobile screen
                                      sizes.

  NFR-USE-002                         Public warnings shall use clear
                                      language and identify the affected
                                      location, hazard, source, and issue
                                      time.

  NFR-USE-003                         Important alert states shall not
                                      rely on color alone.

  NFR-USE-004                         The system shall provide readable
                                      labels, meaningful icons, and
                                      consistent navigation.

  NFR-USE-005                         The public portal should follow
                                      applicable accessibility practices.

  NFR-USE-006                         Critical user workflows shall be
                                      usable on supported mobile
                                      browsers.
  -----------------------------------------------------------------------

## 4.6 Maintainability and Extensibility

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  NFR-MNT-001                         The backend shall use modular
                                      boundaries and dependency
                                      injection.

  NFR-MNT-002                         External data connectors shall be
                                      replaceable or extendable without
                                      rewriting unrelated application
                                      modules.

  NFR-MNT-003                         API contracts shall be documented
                                      through OpenAPI.

  NFR-MNT-004                         The system shall use database
                                      migrations and controlled schema
                                      versioning.

  NFR-MNT-005                         The system shall provide structured
                                      application logging and health
                                      checks.

  NFR-MNT-006                         Automated tests shall cover
                                      critical business rules and
                                      integration workflows.
  -----------------------------------------------------------------------

## 4.7 Scalability

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  NFR-SCL-001                         Background data ingestion shall be
                                      independently scalable from
                                      user-facing API workloads.

  NFR-SCL-002                         Notification processing shall
                                      support queued or otherwise
                                      decoupled delivery.

  NFR-SCL-003                         The system shall support adding new
                                      hazard categories and data
                                      connectors through configuration
                                      and modular development.

  NFR-SCL-004                         The database and application
                                      architecture shall support future
                                      increases in observations,
                                      incidents, users, and geographic
                                      datasets.
  -----------------------------------------------------------------------

## 4.8 Interoperability

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  NFR-INT-001                         The backend shall expose documented
                                      REST APIs for frontend and approved
                                      system integrations.

  NFR-INT-002                         The system shall support JSON-based
                                      data exchange where supported by
                                      external providers.

  NFR-INT-003                         The integration layer shall support
                                      alternative approved ingestion
                                      methods such as CSV, GeoJSON, and
                                      structured file imports where
                                      needed.

  NFR-INT-004                         Date and time values shall be
                                      stored consistently using UTC and
                                      displayed in the appropriate local
                                      time zone.

  NFR-INT-005                         Measurements shall retain their
                                      units and be converted only through
                                      explicit, validated rules.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 5. System Modules

The following modules define the proposed logical application
boundaries.

  -----------------------------------------------------------------------
  Module                              Main responsibilities
  ----------------------------------- -----------------------------------
  Identity and Access Management      Authentication, users, roles,
                                      permissions, barangay assignments

  Data Source Management              Provider registry, connector
                                      settings, sync status, data quality

  Weather Intelligence                Weather observations, forecasts,
                                      rainfall, wind, cyclone bulletins

  Hazard Monitoring                   Earthquake, tsunami, flood,
                                      landslide, storm surge, volcano,
                                      fire and other hazard records

  Geographic Intelligence             Barangay boundaries, susceptibility
                                      layers, spatial queries, map
                                      features

  Risk Assessment                     Rules, thresholds, correlation,
                                      assessment history

  Alert Management                    Alert generation, classification,
                                      lifecycle, recipient targeting

  Notification Management             SMS, email, push, in-app delivery,
                                      retries, delivery records

  Incident Management                 Citizen reports, validation,
                                      incident lifecycle, attachments

  Response Coordination               Responder teams, assignments,
                                      status updates, field reports

  Evacuation Management               Evacuation centers, capacity,
                                      availability, occupancy updates

  Resource Management                 Vehicles, equipment, supplies,
                                      deployments

  Dashboard and Analytics             Operational summaries, maps,
                                      history, reports

  Audit and Monitoring                Audit trail, connector health,
                                      background-job status, application
                                      health
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 6. Proposed Technical Architecture

## 6.1 Architecture Style

ALERT shall initially use a modular monolith architecture.

The solution will contain a web API host and one or more background
worker hosts. Business capabilities will be organized into modules with
explicit interfaces and dependencies.

This approach is intended to:

-   Keep initial development and deployment manageable.
-   Avoid unnecessary microservice infrastructure.
-   Isolate external integrations from core business logic.
-   Allow independent background processing.
-   Support later extraction of high-load components if required.

## 6.2 Backend Technology

  -----------------------------------------------------------------------
  Concern                             Proposed technology
  ----------------------------------- -----------------------------------
  Runtime                             .NET 10

  API                                 ASP.NET Core Web API

  ORM                                 Entity Framework Core

  Database                            Microsoft SQL Server

  Authentication                      ASP.NET Core Identity

  Authorization                       Role- and policy-based
                                      authorization

  Real-time communication             SignalR

  Background processing               .NET Worker Services / Hosted
                                      Services

  API documentation                   Swagger / OpenAPI

  Logging                             Microsoft.Extensions.Logging with
                                      structured logging provider

  Health checks                       ASP.NET Core Health Checks

  Validation                          Explicit application-level
                                      validation

  Mapping                             Leaflet on frontend; SQL Server
                                      spatial features on backend
  -----------------------------------------------------------------------

## 6.3 Frontend Technology

  Concern             Proposed technology
  ------------------- -------------------------------------------------
  Framework           React
  Language            TypeScript
  Build tool          Vite
  Routing             React Router
  API communication   Fetch or Axios through a centralized API client
  Server state        TanStack Query or an equivalent query library
  Mapping             Leaflet
  Real-time updates   SignalR JavaScript client
  UI styling          Tailwind CSS or an approved component system
  Forms               React Hook Form or controlled forms
  Charts              An approved React charting library

## 6.4 Database Technology

Microsoft SQL Server shall serve as the primary transactional and
historical database.

The design shall use:

-   Relational tables for operational records.
-   Foreign keys and appropriate constraints.
-   Spatial data types for supported geographic geometries.
-   Indexes for frequently queried time, status, source, and geographic
    fields.
-   UTC timestamps.
-   Controlled retention and archival policies.
-   Database migrations.

Large raw payloads and attachments may be stored using a file/object
storage abstraction, with metadata and references stored in SQL Server.

## 6.5 Background Processing

Background workers shall handle:

-   Scheduled provider synchronization.
-   Incoming webhook processing.
-   Data validation and normalization.
-   Hazard rule evaluation.
-   Alert generation.
-   Notification dispatch and retry.
-   Data freshness checks.
-   Expiration of time-limited events and alerts.
-   Scheduled reporting and maintenance tasks.

The implementation shall use durable job tracking or a persistent
queue/outbox design for important processing. In-memory background
queues alone shall not be relied upon for critical alert delivery.

## 6.6 Real-Time Communication

SignalR shall be used to deliver updates to connected clients,
including:

-   New alert announcements.
-   Alert updates and cancellations.
-   Dashboard metric changes.
-   Incident status changes.
-   Responder assignment updates.
-   Evacuation-center status changes.

SignalR shall not be the only notification mechanism. Disconnected users
must still be able to retrieve persisted alerts and notifications when
they reconnect.

------------------------------------------------------------------------

# 7. Proposed Solution and Project Structure

The solution should be named `ALERT.sln`.

``` text
ALERT/
│
├── src/
│   │
│   ├── ALERT.API/
│   │   ├── Controllers/
│   │   ├── Hubs/
│   │   ├── Middleware/
│   │   ├── Filters/
│   │   ├── Extensions/
│   │   ├── Configuration/
│   │   └── Program.cs
│   │
│   ├── ALERT.Application/
│   │   ├── Common/
│   │   │   ├── Interfaces/
│   │   │   ├── Models/
│   │   │   ├── Exceptions/
│   │   │   └── Behaviors/
│   │   ├── Identity/
│   │   ├── DataSources/
│   │   ├── Weather/
│   │   ├── Hazards/
│   │   ├── Geography/
│   │   ├── RiskAssessment/
│   │   ├── Alerts/
│   │   ├── Notifications/
│   │   ├── Incidents/
│   │   ├── Response/
│   │   ├── Evacuation/
│   │   ├── Resources/
│   │   ├── Dashboard/
│   │   └── Analytics/
│   │
│   ├── ALERT.Domain/
│   │   ├── Common/
│   │   ├── Entities/
│   │   ├── Enums/
│   │   ├── ValueObjects/
│   │   ├── Events/
│   │   └── Rules/
│   │
│   ├── ALERT.Infrastructure/
│   │   ├── Persistence/
│   │   │   ├── Context/
│   │   │   ├── Configurations/
│   │   │   ├── Migrations/
│   │   │   └── Repositories/
│   │   ├── Identity/
│   │   ├── DataSources/
│   │   │   ├── PAGASA/
│   │   │   ├── PHIVOLCS/
│   │   │   ├── MGB/
│   │   │   ├── GeoRiskPH/
│   │   │   ├── NDRRMC/
│   │   │   └── Supplemental/
│   │   ├── Notifications/
│   │   ├── FileStorage/
│   │   ├── Geospatial/
│   │   └── Observability/
│   │
│   ├── ALERT.Worker/
│   │   ├── Jobs/
│   │   ├── Consumers/
│   │   ├── Scheduling/
│   │   └── Program.cs
│   │
│   └── ALERT.Contracts/
│       ├── Requests/
│       ├── Responses/
│       ├── Events/
│       └── Integration/
│
├── client/
│   └── alert-web/
│       ├── public/
│       └── src/
│           ├── app/
│           ├── assets/
│           ├── components/
│           ├── features/
│           │   ├── auth/
│           │   ├── dashboard/
│           │   ├── weather/
│           │   ├── hazards/
│           │   ├── map/
│           │   ├── alerts/
│           │   ├── incidents/
│           │   ├── responders/
│           │   ├── evacuation/
│           │   ├── resources/
│           │   ├── reports/
│           │   └── administration/
│           ├── hooks/
│           ├── layouts/
│           ├── lib/
│           ├── routes/
│           ├── services/
│           ├── types/
│           └── main.tsx
│
├── tests/
│   ├── ALERT.Domain.Tests/
│   ├── ALERT.Application.Tests/
│   ├── ALERT.Infrastructure.Tests/
│   └── ALERT.API.Tests/
│
├── docs/
│   ├── requirements/
│   ├── architecture/
│   ├── api/
│   ├── database/
│   └── operations/
│
├── deployment/
│   ├── scripts/
│   ├── configuration/
│   └── monitoring/
│
└── ALERT.sln
```

### Project dependency rules

-   `ALERT.Domain` shall not depend on infrastructure or API projects.
-   `ALERT.Application` may depend on `ALERT.Domain`.
-   `ALERT.Infrastructure` shall implement interfaces defined by the
    application layer and may depend on the domain layer.
-   `ALERT.API` shall compose application and infrastructure services.
-   `ALERT.Worker` shall use application services and infrastructure
    implementations.
-   `ALERT.Contracts` shall contain transport and integration contracts,
    not business logic.
-   The React frontend shall communicate with the backend through
    documented APIs and SignalR.

------------------------------------------------------------------------

# 8. Proposed Database Schema

The following is the initial logical database design. It identifies core
entities and relationships; final column types, constraints, indexes,
spatial reference systems, and normalization decisions shall be
established during detailed database design.

## 8.1 Identity and Access

### Users

  Column        Type               Description
  ------------- ------------------ --------------------
  Id            uniqueidentifier   Primary key
  UserName      nvarchar(256)      Login name
  Email         nvarchar(256)      Email address
  PhoneNumber   nvarchar(30)       Contact number
  FullName      nvarchar(200)      Display name
  IsActive      bit                Account status
  CreatedAt     datetimeoffset     Creation timestamp

Identity framework tables for passwords, claims, tokens, roles, and
user-role relationships shall also be included.

### Roles

  Column        Type               Description
  ------------- ------------------ ------------------
  Id            uniqueidentifier   Primary key
  Name          nvarchar(100)      Role name
  Description   nvarchar(300)      Role description

### UserBarangays

  Column       Type               Description
  ------------ ------------------ --------------------
  UserId       uniqueidentifier   User reference
  BarangayId   uniqueidentifier   Barangay reference
  IsPrimary    bit                Primary assignment

This table supports barangay-scoped access.

## 8.2 Geographic Reference Data

### Barangays

  Column           Type               Description
  ---------------- ------------------ ---------------------------------------
  Id               uniqueidentifier   Primary key
  Code             nvarchar(30)       Official reference code, if available
  Name             nvarchar(150)      Barangay name
  Boundary         geography          Geographic boundary
  IsActive         bit                Record status
  DataSource       nvarchar(200)      Boundary source
  DatasetVersion   nvarchar(100)      Dataset version
  UpdatedAt        datetimeoffset     Update timestamp

### GeographicFeatures

  Column        Type               Description
  ------------- ------------------ -------------------------------------
  Id            uniqueidentifier   Primary key
  FeatureType   nvarchar(80)       River, facility, coastal zone, etc.
  Name          nvarchar(200)      Feature name
  Geometry      geography          Geographic representation
  SourceId      uniqueidentifier   Dataset source
  UpdatedAt     datetimeoffset     Update timestamp

### HazardSusceptibilityAreas

  Column                Type               Description
  --------------------- ------------------ -------------------------------
  Id                    uniqueidentifier   Primary key
  HazardTypeId          uniqueidentifier   Hazard reference
  Name                  nvarchar(200)      Area name
  Geometry              geography          Susceptibility geometry
  SusceptibilityLevel   nvarchar(50)       Source-defined classification
  SourceId              uniqueidentifier   Data source
  DatasetVersion        nvarchar(100)      Dataset version
  PublishedAt           datetimeoffset     Source publication time

## 8.3 Data Sources and Observations

### DataSources

  Column                   Type               Description
  ------------------------ ------------------ ---------------------------------
  Id                       uniqueidentifier   Primary key
  Code                     nvarchar(50)       Unique provider code
  Name                     nvarchar(200)      Provider name
  SourceType               nvarchar(50)       API, feed, file, sensor, manual
  BaseUrl                  nvarchar(500)      Endpoint or provider location
  IsEnabled                bit                Integration status
  PollingIntervalSeconds   int                Configured interval
  LastAttemptAt            datetimeoffset     Last retrieval attempt
  LastSuccessAt            datetimeoffset     Last successful retrieval
  LastStatus               nvarchar(50)       Connector status

Secrets and credentials shall be stored separately in an approved
secret-management mechanism, not as plaintext in this table.

### ExternalObservations

  -----------------------------------------------------------------------
  Column                  Type                    Description
  ----------------------- ----------------------- -----------------------
  Id                      uniqueidentifier        Primary key

  DataSourceId            uniqueidentifier        Source reference

  ExternalId              nvarchar(200)           Provider identifier

  HazardTypeId            uniqueidentifier        Hazard reference,
                                                  nullable where
                                                  applicable

  ObservationType         nvarchar(100)           Rainfall, wind speed,
                                                  earthquake magnitude,
                                                  etc.

  NumericValue            decimal(18,6)           Measurement

  Unit                    nvarchar(30)            Measurement unit

  Latitude                float                   Latitude

  Longitude               float                   Longitude

  Location                geography               Spatial location, if
                                                  available

  ObservedAt              datetimeoffset          Source observation time

  RetrievedAt             datetimeoffset          ALERT retrieval time

  QualityStatus           nvarchar(50)            Validation status

  RawPayloadReference     nvarchar(500)           Raw payload location,
                                                  if retained
  -----------------------------------------------------------------------

A unique constraint or equivalent idempotency mechanism shall be applied
using the source and external observation identity.

### WeatherForecasts

  Column              Type               Description
  ------------------- ------------------ -------------------
  Id                  uniqueidentifier   Primary key
  DataSourceId        uniqueidentifier   Source reference
  LocationName        nvarchar(200)      Forecast area
  Latitude            float              Latitude
  Longitude           float              Longitude
  ForecastType        nvarchar(100)      Forecast category
  ForecastValue       decimal(18,6)      Forecast value
  Unit                nvarchar(30)       Unit
  ForecastIssuedAt    datetimeoffset     Issue time
  ForecastValidFrom   datetimeoffset     Validity start
  ForecastValidTo     datetimeoffset     Validity end

### DataIngestionLogs

  Column            Type               Description
  ----------------- ------------------ ------------------------------
  Id                uniqueidentifier   Primary key
  DataSourceId      uniqueidentifier   Source reference
  JobReference      nvarchar(100)      Job or correlation reference
  StartedAt         datetimeoffset     Start time
  CompletedAt       datetimeoffset     Completion time
  Status            nvarchar(50)       Success, failed, partial
  RecordsReceived   int                Received count
  RecordsAccepted   int                Accepted count
  RecordsRejected   int                Rejected count
  ErrorSummary      nvarchar(2000)     Failure summary

## 8.4 Hazard and Risk Records

### HazardTypes

  Column        Type               Description
  ------------- ------------------ --------------------
  Id            uniqueidentifier   Primary key
  Code          nvarchar(50)       Unique hazard code
  Name          nvarchar(150)      Hazard name
  Description   nvarchar(500)      Description
  IsActive      bit                Availability

### HazardEvents

  -----------------------------------------------------------------------
  Column                  Type                    Description
  ----------------------- ----------------------- -----------------------
  Id                      uniqueidentifier        Primary key

  HazardTypeId            uniqueidentifier        Hazard reference

  DataSourceId            uniqueidentifier        Originating source,
                                                  nullable

  ExternalEventId         nvarchar(200)           External event
                                                  reference

  Title                   nvarchar(250)           Event title

  Description             nvarchar(max)           Event description

  EventStatus             nvarchar(50)            Detected, active,
                                                  closed, etc.

  SourceClassification    nvarchar(100)           Original source
                                                  classification

  StartedAt               datetimeoffset          Event start

  UpdatedAt               datetimeoffset          Latest update

  ExpiresAt               datetimeoffset          Expiration, if known

  AffectedArea            geography               Event geometry, if
                                                  available

  VerificationStatus      nvarchar(50)            Unverified, verified,
                                                  official source
  -----------------------------------------------------------------------

### RiskRules

  Column              Type               Description
  ------------------- ------------------ ------------------------------
  Id                  uniqueidentifier   Primary key
  HazardTypeId        uniqueidentifier   Hazard reference
  Name                nvarchar(200)      Rule name
  Description         nvarchar(1000)     Rule description
  RuleConfiguration   nvarchar(max)      Versioned rule configuration
  Version             int                Rule version
  IsEnabled           bit                Active status
  EffectiveFrom       datetimeoffset     Start of validity
  EffectiveTo         datetimeoffset     End of validity, nullable

Rule configurations shall be validated and versioned. Arbitrary
executable code shall not be stored in the database as a rule.

### RiskAssessments

  -----------------------------------------------------------------------
  Column                  Type                    Description
  ----------------------- ----------------------- -----------------------
  Id                      uniqueidentifier        Primary key

  HazardEventId           uniqueidentifier        Related event

  BarangayId              uniqueidentifier        Assessed barangay

  RiskLevel               int                     Internal ALERT risk
                                                  level

  RiskScore               decimal(8,3)            Optional numeric score

  AssessmentSummary       nvarchar(2000)          Explanation

  RuleVersion             int                     Rule version applied

  EvidenceReference       nvarchar(max)           Structured evidence
                                                  references

  AssessedAt              datetimeoffset          Assessment time

  ConfidenceLevel         nvarchar(50)            Defined confidence
                                                  category, if supported
  -----------------------------------------------------------------------

## 8.5 Alerts and Notifications

### Alerts

  -----------------------------------------------------------------------
  Column                  Type                    Description
  ----------------------- ----------------------- -----------------------
  Id                      uniqueidentifier        Primary key

  HazardEventId           uniqueidentifier        Related hazard event

  AlertCode               nvarchar(50)            Unique alert reference

  Title                   nvarchar(250)           Alert title

  Message                 nvarchar(max)           Alert content

  AlertType               nvarchar(50)            Official advisory or
                                                  internal alert

  Classification          nvarchar(100)           Original or internal
                                                  classification

  Status                  nvarchar(50)            Draft, active, updated,
                                                  cancelled, expired

  SourceId                uniqueidentifier        Originating source,
                                                  nullable

  IssuedAt                datetimeoffset          Issue time

  EffectiveFrom           datetimeoffset          Effective start

  ExpiresAt               datetimeoffset          Expiration

  ApprovalStatus          nvarchar(50)            Not required, pending,
                                                  approved, rejected

  ApprovedBy              uniqueidentifier        Approving user,
                                                  nullable

  ApprovedAt              datetimeoffset          Approval time, nullable
  -----------------------------------------------------------------------

### AlertBarangays

  Column       Type               Description
  ------------ ------------------ -------------------
  AlertId      uniqueidentifier   Alert reference
  BarangayId   uniqueidentifier   Affected barangay

### Notifications

  -----------------------------------------------------------------------
  Column                  Type                    Description
  ----------------------- ----------------------- -----------------------
  Id                      uniqueidentifier        Primary key

  AlertId                 uniqueidentifier        Alert reference

  UserId                  uniqueidentifier        Recipient, nullable for
                                                  subscription-based
                                                  delivery

  Channel                 nvarchar(50)            In-app, SMS, email,
                                                  push

  DestinationReference    nvarchar(300)           Masked or protected
                                                  destination

  Status                  nvarchar(50)            Pending, sent,
                                                  delivered, failed

  AttemptCount            int                     Number of attempts

  CreatedAt               datetimeoffset          Creation time

  SentAt                  datetimeoffset          Dispatch time

  DeliveredAt             datetimeoffset          Delivery time, if
                                                  provided

  ProviderReference       nvarchar(200)           Provider message ID
  -----------------------------------------------------------------------

### AlertAcknowledgments

  -----------------------------------------------------------------------
  Column                  Type                    Description
  ----------------------- ----------------------- -----------------------
  Id                      uniqueidentifier        Primary key

  AlertId                 uniqueidentifier        Alert reference

  UserId                  uniqueidentifier        Acknowledging user

  AcknowledgedAt          datetimeoffset          Acknowledgment time

  AcknowledgmentType      nvarchar(50)            Viewed, received,
                                                  action confirmed
  -----------------------------------------------------------------------

A notification provider's delivery receipt shall not be treated as a
user's acknowledgment.

## 8.6 Incident and Response Records

### Incidents

  -----------------------------------------------------------------------
  Column                  Type                    Description
  ----------------------- ----------------------- -----------------------
  Id                      uniqueidentifier        Primary key

  IncidentCode            nvarchar(50)            Unique incident
                                                  reference

  HazardTypeId            uniqueidentifier        Hazard category

  ReportedByUserId        uniqueidentifier        Reporter, nullable

  BarangayId              uniqueidentifier        Associated barangay

  Title                   nvarchar(250)           Incident title

  Description             nvarchar(max)           Incident description

  Latitude                float                   Latitude

  Longitude               float                   Longitude

  Location                geography               Spatial point

  Priority                nvarchar(50)            Operational priority

  VerificationStatus      nvarchar(50)            Unverified, verified,
                                                  rejected

  Status                  nvarchar(50)            Submitted, reviewed,
                                                  assigned, responding,
                                                  resolved, closed

  ReportedAt              datetimeoffset          Report time

  ResolvedAt              datetimeoffset          Resolution time
  -----------------------------------------------------------------------

### IncidentAttachments

  Column             Type               Description
  ------------------ ------------------ -----------------------
  Id                 uniqueidentifier   Primary key
  IncidentId         uniqueidentifier   Incident reference
  FileName           nvarchar(255)      Original filename
  StorageReference   nvarchar(500)      Stored file reference
  ContentType        nvarchar(100)      MIME type
  FileSize           bigint             Size in bytes
  UploadedBy         uniqueidentifier   Uploader
  UploadedAt         datetimeoffset     Upload time

### Responders

  Column               Type               Description
  -------------------- ------------------ ----------------------------------
  Id                   uniqueidentifier   Primary key
  UserId               uniqueidentifier   User reference
  TeamId               uniqueidentifier   Team reference, nullable
  Designation          nvarchar(100)      Responder designation
  AvailabilityStatus   nvarchar(50)       Available, assigned, unavailable
  ContactReference     nvarchar(100)      Protected contact reference

### ResponseTeams

  Column        Type               Description
  ------------- ------------------ -------------------------------------
  Id            uniqueidentifier   Primary key
  Name          nvarchar(150)      Team name
  Description   nvarchar(500)      Team description
  BarangayId    uniqueidentifier   Home or assigned barangay, nullable
  IsActive      bit                Team status

### ResponseAssignments

  -----------------------------------------------------------------------
  Column                  Type                    Description
  ----------------------- ----------------------- -----------------------
  Id                      uniqueidentifier        Primary key

  IncidentId              uniqueidentifier        Incident reference

  ResponseTeamId          uniqueidentifier        Assigned team

  AssignedBy              uniqueidentifier        Assigning user

  Status                  nvarchar(50)            Assigned, acknowledged,
                                                  en route, on scene,
                                                  completed

  AssignedAt              datetimeoffset          Assignment time

  AcknowledgedAt          datetimeoffset          Acknowledgment time

  CompletedAt             datetimeoffset          Completion time
  -----------------------------------------------------------------------

### IncidentUpdates

  Column       Type               Description
  ------------ ------------------ ----------------------------
  Id           uniqueidentifier   Primary key
  IncidentId   uniqueidentifier   Incident reference
  UserId       uniqueidentifier   Reporting user
  UpdateType   nvarchar(80)       Status, field report, note
  Message      nvarchar(max)      Update content
  CreatedAt    datetimeoffset     Creation time

## 8.7 Evacuation and Resources

### EvacuationCenters

  Column             Type               Description
  ------------------ ------------------ ------------------------------------
  Id                 uniqueidentifier   Primary key
  Name               nvarchar(200)      Center name
  BarangayId         uniqueidentifier   Barangay
  Address            nvarchar(500)      Address
  Latitude           float              Latitude
  Longitude          float              Longitude
  Location           geography          Spatial point
  Capacity           int                Approved capacity
  CurrentOccupancy   int                Latest reported occupancy
  Status             nvarchar(50)       Available, open, full, unavailable
  LastUpdatedAt      datetimeoffset     Latest update

### EvacuationRecords

  Column               Type               Description
  -------------------- ------------------ ----------------------------
  Id                   uniqueidentifier   Primary key
  EvacuationCenterId   uniqueidentifier   Center reference
  IncidentId           uniqueidentifier   Related incident, nullable
  ReportedCount        int                Reported evacuee count
  RecordedAt           datetimeoffset     Record time
  RecordedBy           uniqueidentifier   Authorized user

### Resources

  -----------------------------------------------------------------------
  Column                  Type                    Description
  ----------------------- ----------------------- -----------------------
  Id                      uniqueidentifier        Primary key

  ResourceCode            nvarchar(50)            Unique resource code

  Name                    nvarchar(200)           Resource name

  Category                nvarchar(100)           Vehicle, equipment,
                                                  supply

  Quantity                decimal(18,2)           Quantity

  Unit                    nvarchar(30)            Unit

  AvailabilityStatus      nvarchar(50)            Available, deployed,
                                                  unavailable

  AssignedBarangayId      uniqueidentifier        Responsible barangay,
                                                  nullable

  UpdatedAt               datetimeoffset          Update time
  -----------------------------------------------------------------------

### ResourceDeployments

  Column             Type               Description
  ------------------ ------------------ ------------------------------
  Id                 uniqueidentifier   Primary key
  ResourceId         uniqueidentifier   Resource reference
  IncidentId         uniqueidentifier   Incident reference
  QuantityDeployed   decimal(18,2)      Deployed quantity
  DeployedAt         datetimeoffset     Deployment time
  ReturnedAt         datetimeoffset     Return time, nullable
  Status             nvarchar(50)       Deployed, returned, consumed

## 8.8 Audit and Operational Records

### AuditLogs

  Column       Type               Description
  ------------ ------------------ ------------------------------------
  Id           uniqueidentifier   Primary key
  UserId       uniqueidentifier   Actor, nullable for system actions
  ActorType    nvarchar(50)       User or system
  Action       nvarchar(150)      Action performed
  EntityType   nvarchar(100)      Affected entity
  EntityId     nvarchar(100)      Affected record
  Details      nvarchar(max)      Structured audit details
  IpAddress    nvarchar(50)       Source address, where appropriate
  CreatedAt    datetimeoffset     Event time

### BackgroundJobLogs

  Column         Type               Description
  -------------- ------------------ -------------------------------------
  Id             uniqueidentifier   Primary key
  JobType        nvarchar(100)      Job category
  JobReference   nvarchar(100)      Correlation reference
  Status         nvarchar(50)       Pending, running, succeeded, failed
  StartedAt      datetimeoffset     Start time
  CompletedAt    datetimeoffset     Completion time
  ErrorDetails   nvarchar(max)      Error details

------------------------------------------------------------------------

# 9. Data Relationships

The principal relationships are:

-   One user may have multiple roles.
-   One user may be assigned to multiple barangays through
    `UserBarangays`.
-   One data source may produce many external observations.
-   One data source may produce many hazard events.
-   One hazard type may have many hazard events.
-   One hazard event may have multiple risk assessments.
-   One hazard event may have multiple alerts.
-   One alert may affect multiple barangays through `AlertBarangays`.
-   One alert may produce many notification records.
-   One alert may have multiple acknowledgments.
-   One incident may have multiple attachments and incident updates.
-   One incident may have multiple response assignments.
-   One response team may receive multiple assignments.
-   One evacuation center may have multiple evacuation records.
-   One resource may have multiple deployment records.
-   User and system actions may generate audit records.

The final physical database model shall include appropriate foreign
keys, unique constraints, delete behaviors, indexes, and spatial
indexes.

------------------------------------------------------------------------

# 10. API Design

## 10.1 API Conventions

-   Base route: `/api/v1`
-   Format: JSON
-   Authentication: Bearer token for protected endpoints.
-   Dates: ISO 8601 timestamps.
-   Stored timestamps: UTC.
-   Pagination: Page-based or cursor-based, consistently applied.
-   Errors: Consistent problem-details response format.
-   Versioning: URL-based versioning for the initial API.
-   Documentation: OpenAPI / Swagger.

## 10.2 Proposed API Groups

  ----------------------------------------------------------------------------------
  API group               Example route                      Purpose
  ----------------------- ---------------------------------- -----------------------
  Authentication          `/api/v1/auth/login`               Authentication

  Users                   `/api/v1/users`                    User administration

  Barangays               `/api/v1/barangays`                Barangay reference data

  Data sources            `/api/v1/data-sources`             Connector
                                                             administration

  Synchronization         `/api/v1/data-sources/{id}/sync`   Authorized
                                                             synchronization control

  Weather                 `/api/v1/weather/current`          Current weather

  Forecasts               `/api/v1/weather/forecasts`        Weather forecasts

  Hazards                 `/api/v1/hazards`                  Hazard events

  Risk assessments        `/api/v1/risk-assessments`         Internal assessments

  Alerts                  `/api/v1/alerts`                   Alert records

  Notifications           `/api/v1/notifications`            User notifications

  Incidents               `/api/v1/incidents`                Incident reporting and
                                                             management

  Responders              `/api/v1/responders`               Responder records

  Assignments             `/api/v1/response-assignments`     Response deployment

  Evacuation              `/api/v1/evacuation-centers`       Center information

  Resources               `/api/v1/resources`                Resource records

  Dashboard               `/api/v1/dashboard/overview`       Operational summaries

  Reports                 `/api/v1/reports`                  Historical and
                                                             operational reports
  ----------------------------------------------------------------------------------

These routes are proposed contracts and may be refined during API
design.

## 10.3 Real-Time Hubs

Proposed SignalR hubs:

-   `/hubs/alerts`
-   `/hubs/incidents`
-   `/hubs/operations`
-   `/hubs/dashboard`

Connections shall be authorized and grouped by appropriate roles, user
subscriptions, and barangay scope. Sensitive operational updates shall
not be broadcast to public clients.

------------------------------------------------------------------------

# 11. Automated Monitoring and Notification Workflow

## 11.1 General Workflow

1.  A scheduled worker or approved webhook receives external data.
2.  The connector validates the provider response.
3.  The system stores the raw response or its permitted reference.
4.  The normalized observation is persisted.
5.  The system checks for duplicate observations and events.
6.  Relevant hazard assessment rules are evaluated.
7.  The system creates or updates a hazard event or risk assessment.
8.  The alert policy determines whether a notification is eligible.
9.  The system determines affected geographic areas and recipient
    groups.
10. Any required approval is checked.
11. Notifications are placed in a durable delivery queue or outbox.
12. Notification workers dispatch messages through configured channels.
13. Provider responses and delivery attempts are recorded.
14. Connected clients receive real-time updates.
15. The system continues monitoring for updates, cancellation,
    expiration, or all-clear information.

## 11.2 Notification Policy

Each alert policy shall define:

-   Trigger condition.
-   Hazard category.
-   Data sources permitted as evidence.
-   Required data freshness.
-   Geographic targeting rule.
-   Internal classification.
-   Recipient groups.
-   Notification channels.
-   Message template.
-   Escalation interval.
-   Expiration behavior.
-   Whether human approval is required.
-   Authorized approver role, where applicable.

## 11.3 Safety Requirements

-   Official source advisories must retain their source attribution and
    classification.
-   Internal algorithmic assessments must be explicitly labeled as
    internal assessments.
-   The system shall not infer that the absence of an advisory means
    there is no hazard.
-   Conflicting data shall be flagged rather than silently resolved.
-   A source outage shall not be converted into a Normal risk state.
-   High-impact public messages shall use validated templates.
-   Evacuation instructions shall follow approved LGU authority and
    procedures.
-   All alert policy changes and notification actions shall be
    auditable.
-   Critical notifications shall support retry, escalation, and
    operational visibility.
-   A public user report shall not be treated as a verified incident
    until reviewed under the approved process.

------------------------------------------------------------------------

# 12. User Interface Requirements

## 12.1 CDRRMO Command Dashboard

The command dashboard shall provide:

-   City-wide map.
-   Active hazard events.
-   Current official advisories.
-   Internal risk assessments.
-   Barangay status overview.
-   Data-source health and freshness.
-   Active incidents.
-   Response assignments.
-   Evacuation-center information.
-   Recent notifications.
-   Operational activity history.

## 12.2 Barangay Portal

The barangay portal shall provide:

-   Barangay-specific monitoring.
-   Relevant active alerts.
-   Local incident submission.
-   Incident status tracking.
-   Alert acknowledgment.
-   Evacuation-center status.
-   Authorized local reports.

## 12.3 Responder Portal

The responder portal shall provide:

-   Assigned incidents.
-   Incident details and location.
-   Assignment acknowledgment.
-   Response status updates.
-   Field reports.
-   Attachment submission.
-   Relevant emergency instructions.

## 12.4 Public Portal

The public portal shall provide:

-   Public weather information.
-   Official advisories.
-   Publicly approved internal risk notifications.
-   Affected locations.
-   Preparedness information.
-   Designated evacuation-center details.
-   Public incident reporting.
-   Subscription and notification preferences.

The public portal shall not expose private contact information,
sensitive incident details, or internal response coordination
information.

------------------------------------------------------------------------

# 13. MVP Implementation Plan

The MVP shall establish a working, testable monitoring and notification
platform before implementing the full emergency operations capability.

## Phase 1 -- Foundation and Access Management

**Objectives:**

-   Create the solution structure.
-   Configure ASP.NET Core Web API and React TypeScript.
-   Establish SQL Server and EF Core.
-   Implement authentication and authorization.
-   Create barangay reference records.
-   Implement audit logging.
-   Establish API documentation and development environments.

**Deliverables:**

-   Working login and user administration.
-   Role and barangay assignment.
-   Initial database migrations.
-   Application shell and navigation.
-   Basic system administration dashboard.

**Acceptance criteria:**

-   Authorized users can sign in.
-   Protected endpoints enforce role and geographic access.
-   Administrators can manage users and roles.
-   Barangay records can be managed by authorized users.
-   Security-sensitive actions are audited.

## Phase 2 -- External Data Integration

**Objectives:**

-   Establish the connector interface.
-   Implement the first approved weather data connector.
-   Implement data-source configuration and health monitoring.
-   Normalize and persist incoming observations.
-   Implement retry, deduplication, and data freshness checks.

**Deliverables:**

-   Connector framework.
-   At least one functioning authorized external weather integration.
-   Data-source registry.
-   Synchronization logs.
-   Observation history.

**Acceptance criteria:**

-   The connector retrieves data using its approved access method.
-   Valid observations are stored.
-   Duplicate records are not processed repeatedly.
-   Failed synchronization is logged.
-   Stale data is visibly identified.

## Phase 3 -- Weather and Hazard Dashboard

**Objectives:**

-   Display available weather information.
-   Display official source advisories.
-   Implement hazard event records.
-   Implement the initial city-wide dashboard.
-   Implement barangay-level geographic visualization.

**Deliverables:**

-   Weather dashboard.
-   Hazard event dashboard.
-   Interactive Alaminos City map.
-   Initial barangay boundary dataset.
-   Source and freshness indicators.

**Acceptance criteria:**

-   Authorized users can view current imported data.
-   Observed and forecast data are distinguishable.
-   Hazard events are displayed with their source and timestamps.
-   Barangay filtering works correctly.
-   The system displays stale or unavailable data.

## Phase 4 -- Risk Assessment Engine

**Objectives:**

-   Implement configurable hazard rules.
-   Implement the initial rainfall/flood risk assessment workflow.
-   Associate risk assessments with barangays.
-   Record rule versions and assessment evidence.
-   Implement event deduplication and update behavior.

**Deliverables:**

-   Rule configuration.
-   Assessment engine.
-   Risk assessment history.
-   Barangay-level risk visualization.

**Acceptance criteria:**

-   Valid test observations trigger the expected configured rules.
-   Risk assessments identify their evidence and rule version.
-   Stale or missing evidence is handled explicitly.
-   Repeated observations do not create duplicate active events.
-   Internal assessments are clearly distinguished from official
    advisories.

## Phase 5 -- Automated Alerts and Notifications

**Objectives:**

-   Implement alert policy configuration.
-   Implement notification targeting.
-   Integrate in-app notifications.
-   Integrate at least one approved external notification channel,
    subject to provider setup.
-   Implement retry and delivery tracking.
-   Implement alert update, cancellation, and expiration.

**Deliverables:**

-   Alert engine.
-   Notification worker.
-   In-app alert feed.
-   SMS or push integration, subject to provider availability.
-   Notification history and delivery status.

**Acceptance criteria:**

-   A configured test condition generates the expected alert.
-   Notifications are sent only to eligible recipients.
-   Duplicate dispatch is prevented.
-   Failed deliveries are recorded and retried according to policy.
-   Alert updates and cancellations are propagated.
-   Approval requirements are enforced.

## Phase 6 -- Incident and Response Coordination

**Objectives:**

-   Implement citizen and barangay incident reporting.
-   Implement incident review and verification.
-   Implement responder and team records.
-   Implement assignment and status updates.
-   Implement incident history.

**Deliverables:**

-   Incident management.
-   Responder portal.
-   Response assignment workflow.
-   Incident map.

**Acceptance criteria:**

-   A report receives a unique reference number.
-   Authorized personnel can review and verify reports.
-   Responders can view assigned incidents.
-   Assignment updates are recorded.
-   Unauthorized users cannot access restricted incident information.

## Phase 7 -- Evacuation and Resource Management

**Objectives:**

-   Register evacuation centers.
-   Maintain capacity and availability information.
-   Maintain emergency resources.
-   Record resource deployment.

**Deliverables:**

-   Evacuation-center management.
-   Evacuation status dashboard.
-   Resource inventory.
-   Deployment history.

## Phase 8 -- Hardening and Production Readiness

**Objectives:**

-   Conduct functional, integration, security, and load testing.
-   Configure backup and restoration.
-   Establish monitoring and operational support.
-   Validate alert policies with the CDRRMO.
-   Conduct user acceptance testing and training.
-   Prepare deployment and recovery documentation.

**Deliverables:**

-   Production deployment package.
-   Test reports.
-   Backup and recovery procedures.
-   User documentation.
-   Operational handover.
-   Stakeholder acceptance records.

------------------------------------------------------------------------

# 14. MVP Acceptance Criteria

The MVP shall be considered ready for controlled pilot evaluation when
all of the following are satisfied:

1.  The system is deployed in an approved test or pilot environment.
2.  CDRRMO, barangay, responder, and public access experiences are
    available at the agreed MVP scope.
3.  Role-based and barangay-based authorization has been tested.
4.  At least one authorized external data integration is operating.
5.  Data-source health and freshness are visible.
6.  Weather observations and available advisories are displayed.
7.  Initial barangay geographic information is available and validated.
8.  At least one hazard assessment workflow has been tested using
    approved test cases.
9.  Automated in-app notifications are functioning.
10. At least one external notification channel has been tested if the
    required provider and credentials are available.
11. Alert deduplication, update, expiration, and cancellation have been
    tested.
12. Critical alert actions are auditable.
13. Incident submission and review are functioning at the agreed scope.
14. Backup and restoration procedures have been demonstrated.
15. The CDRRMO and designated LGU stakeholders have reviewed the pilot
    and accepted the operational limitations.

The MVP is not a substitute for an independently validated public
warning system. Public operational use requires formal stakeholder
approval, validated data, tested notification coverage, and documented
response procedures.

------------------------------------------------------------------------

# 15. Testing Strategy

## 15.1 Unit Testing

Test:

-   Risk rule evaluation.
-   Classification mapping.
-   Data normalization.
-   Deduplication.
-   Recipient targeting.
-   Alert lifecycle.
-   Authorization policies.
-   Notification retry logic.

## 15.2 Integration Testing

Test:

-   Database persistence.
-   External connector responses.
-   Provider timeout and failure handling.
-   Background job execution.
-   SignalR delivery.
-   Notification provider integration.
-   File storage.
-   Spatial queries.

## 15.3 End-to-End Testing

Test complete workflows:

-   External observation to dashboard.
-   Observation to risk assessment.
-   Risk assessment to alert.
-   Alert to recipient notification.
-   Incident report to responder assignment.
-   Responder update to command dashboard.
-   Alert cancellation to public update.

## 15.4 Security Testing

Test:

-   Unauthorized access.
-   Role escalation.
-   Barangay data isolation.
-   Token handling.
-   Input validation.
-   File upload restrictions.
-   API rate limiting.
-   Secret exposure.
-   Audit log integrity.

## 15.5 Operational and Resilience Testing

Test:

-   External provider downtime.
-   Intermittent internet connectivity.
-   Database restoration.
-   Notification provider failure.
-   Worker restart.
-   Duplicate incoming events.
-   Delayed and out-of-order data.
-   Stale data handling.
-   High-volume notification processing.

------------------------------------------------------------------------

# 16. Deployment and Operations

## 16.1 Proposed Deployment Components

The initial production environment shall contain:

1.  React frontend hosting.
2.  ASP.NET Core API host.
3.  Background worker host.
4.  SQL Server database.
5.  File/object storage.
6.  Notification provider integrations.
7.  Monitoring and logging services.
8.  TLS-enabled reverse proxy or approved ingress.

The API and worker may run on the same physical server initially, but
should be separate processes to allow independent monitoring and
restart.

## 16.2 Backup and Recovery

The deployment shall include:

-   Scheduled database backups.
-   Backup encryption where appropriate.
-   Secure off-site or separate-location backup copies.
-   File storage backup.
-   Documented restoration procedure.
-   Periodic restoration tests.
-   Defined RTO and RPO.
-   Recovery procedures for API and worker services.

## 16.3 Monitoring

Operational monitoring shall cover:

-   API availability.
-   Database connectivity.
-   Worker availability.
-   Connector synchronization.
-   Data freshness.
-   Queue or outbox backlog.
-   Notification failures.
-   Storage capacity.
-   Application exceptions.
-   Authentication and security events.

## 16.4 Internet and Connectivity Limitations

Because ALERT is centralized, local users require network access to the
central platform.

The system should support:

-   Retry after temporary disconnection.
-   Persisted notifications available after reconnection.
-   Clear indication of last successful data synchronization.
-   Mobile-responsive interfaces.
-   Optional offline-capable reporting enhancements in a later phase.

The public must not be led to believe that alerts are current when the
device or platform is disconnected.

------------------------------------------------------------------------

# 17. Security, Governance, and Operational Safety

The project shall establish formal operational governance before
production use.

The following decisions require LGU and CDRRMO approval:

-   Which roles can issue, approve, update, or cancel public alerts.
-   Which official sources are trusted for each hazard.
-   Which internal assessment rules are permitted.
-   Which alert templates may be automatically distributed.
-   Which actions require human approval.
-   Who can issue evacuation orders.
-   Who can verify citizen-submitted incidents.
-   Which information may be shown publicly.
-   How personal information and incident evidence are retained.
-   Who is responsible for data-source agreements and provider
    credentials.
-   Who monitors system availability and notification failures.

The system should follow applicable Philippine laws and regulations,
including the Data Privacy Act of 2012 (Republic Act No. 10173), and
applicable disaster risk reduction and management policies.

ALERT shall not be treated as the sole source of emergency information.
Public communication procedures must retain appropriate official agency
and LGU channels.

------------------------------------------------------------------------

# 18. Risks and Mitigation

  -----------------------------------------------------------------------
  Risk                    Potential impact        Proposed mitigation
  ----------------------- ----------------------- -----------------------
  External API            Missing or delayed      Multiple approved
  unavailable             observations            sources, health
                                                  monitoring, stale-data
                                                  indicators

  Inconsistent provider   Incorrect data          Source-specific
  formats                 interpretation          connectors and
                                                  normalization

  False-positive          Unnecessary alerts      Validated rules,
  assessment                                      evidence display,
                                                  testing, escalation
                                                  policy

  False-negative          Hazard not identified   Do not rely on one
  assessment                                      indicator; preserve
                                                  official advisories and
                                                  human monitoring

  Delayed notification    Residents or personnel  Multiple channels,
                          receive information     retries, delivery
                          late                    monitoring

  Incorrect geographic    Wrong barangays         Use authoritative,
  data                    identified              versioned, validated
                                                  GIS datasets

  Internet outage         Users cannot reach      Clear offline status,
                          centralized services    alternative official
                                                  communication channels

  Unauthorized access     Exposure or misuse of   RBAC, scoped
                          information             authorization, audit
                                                  logs, security testing

  Poor historical data    Weak predictive         Begin with transparent
                          performance             rules; validate
                                                  datasets before ML

  Unapproved automated    Public safety and       Explicit approval
  instructions            governance risk         workflow and authorized
                                                  templates
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 19. Requirements Requiring Stakeholder Validation

The following items must be resolved before final production
requirements are approved.

  -----------------------------------------------------------------------
  ID                      Decision required       Responsible stakeholder
  ----------------------- ----------------------- -----------------------
  TBD-001                 Confirm official        LGU / City Planning
                          barangay boundaries and Office
                          reference codes         

  TBD-002                 Confirm hazard          CDRRMO
                          categories and local    
                          priorities              

  TBD-003                 Obtain available        CDRRMO / Barangays
                          historical disaster and 
                          incident records        

  TBD-004                 Confirm access to       LGU / PAGASA
                          PAGASA data and         
                          permitted integration   
                          methods                 

  TBD-005                 Confirm PHIVOLCS data   LGU / PHIVOLCS
                          access and tsunami      
                          information workflow    

  TBD-006                 Obtain approved hazard  LGU / MGB / GeoRiskPH
                          susceptibility datasets 

  TBD-007                 Define official alert   LGU / CDRRMO
                          approval and            
                          cancellation authority  

  TBD-008                 Approve internal risk   CDRRMO / relevant
                          thresholds and message  technical authorities
                          templates               

  TBD-009                 Select SMS, email, and  LGU / Project team
                          push providers          

  TBD-010                 Define public           CDRRMO
                          incident-report         
                          verification procedure  

  TBD-011                 Define responder access CDRRMO
                          and dispatch procedures 

  TBD-012                 Identify evacuation     LGU / Barangays
                          centers and validate    
                          capacity information    

  TBD-013                 Define hosting,         LGU / IT
                          availability, RTO, and  
                          RPO requirements        

  TBD-014                 Approve privacy, data   LGU / Data Protection
                          retention, and public   Officer
                          disclosure policies     

  TBD-015                 Define expected         LGU / CDRRMO
                          concurrent users and    
                          notification volume     
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 20. Future Enhancements

The following capabilities are outside the initial MVP unless separately
approved:

-   Machine-learning-based flood and rainfall prediction.
-   Automated image-based flood detection.
-   Satellite image analysis.
-   Advanced population exposure analysis.
-   Route and evacuation optimization.
-   Mobile applications for Android and iOS.
-   Offline-capable barangay applications.
-   Advanced resource optimization.
-   Integration with additional national and regional agencies.
-   Historical disaster pattern analysis.
-   Predictive analytics and simulation.
-   Digital twin of selected city infrastructure.
-   Multilingual public notifications.

Machine learning shall only be introduced when suitable historical data,
validation methods, and measurable performance criteria are available.
Predictive output shall be presented as an estimate, not a guaranteed
forecast.

------------------------------------------------------------------------

# 21. Approval and Sign-Off

This document represents the proposed initial requirements baseline for
ALERT. It shall be reviewed and approved by designated stakeholders
before being treated as the final contractual or operational
specification.

  Role                                     Name   Signature   Date
  ---------------------------------------- ------ ----------- ------
  Project Sponsor / LGU Representative                        
  CDRRMO Representative                                       
  Technical / IT Representative                               
  Project Lead                                                
  Data Protection Officer, if designated                      



------------------------------------------------------------------------

# 22. Pangasinan-Wide Monitoring and Geographic Scope (Version 1.1)

## 22.1 Geographic Coverage

ALERT shall be designed for the entire Province of Pangasinan, including
all cities, municipalities, barangays, river systems, watersheds, coastal
areas, and relevant upstream catchments that may influence communities
within the province.

Initial priority locations are:

- Bolinao
- Anda
- Bani
- Sual
- Mabini
- Alaminos City
- Nearby municipalities and other areas identified by the CDRRMO and
  provincial stakeholders

The priority list is an implementation and data-validation priority. It
does not restrict the eventual monitoring boundary. The geographic
reference dataset shall support the complete administrative hierarchy:
province, city/municipality, barangay, watershed/sub-basin, river, and
monitoring station.

## 22.2 Geographic Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-GEO-011 | The system shall maintain province-wide administrative reference data for all cities, municipalities, and barangays in Pangasinan. | Must |
| FR-GEO-012 | The system shall support geographic filtering by province, city/municipality, barangay, watershed, river, and monitoring station. | Must |
| FR-GEO-013 | The system shall maintain river and watershed geographic features from approved public datasets. | Must |
| FR-GEO-014 | The system shall associate rainfall observations and forecasts with their relevant geographic locations and, where possible, watersheds. | Must |
| FR-GEO-015 | The system shall support upstream-to-downstream relationships between river segments and monitoring locations when authoritative or validated data is available. | Should |
| FR-GEO-016 | The system shall identify whether a river or watershed crosses administrative boundaries. | Should |
| FR-GEO-017 | The system shall display the source, publication date, resolution, and version of geographic datasets. | Must |

# 23. Typhoon, Rainfall, River, and Flood Prediction Requirements

## 23.1 Typhoon Track and Impact Monitoring

ALERT shall retrieve available official tropical cyclone bulletins, track
positions, forecast tracks, wind information, and related warnings from
PAGASA through permitted public access methods. Supplemental free data
may be considered only after its terms, limits, and suitability are
validated.

The system shall:

- Display the latest observed or officially reported typhoon position.
- Display forecast track points and uncertainty information when supplied
  by the source.
- Preserve the issuing agency, bulletin identifier, issue time, valid
  period, and original warning classification.
- Estimate which Pangasinan localities may fall within the forecast
  influence area, while clearly identifying this as an ALERT analysis.
- Display the time of the latest successful update and indicate stale or
  unavailable information.
- Never present an internally generated track estimate as a PAGASA
  forecast or official warning.

| ID | Requirement | Priority |
|---|---|---|
| FR-TYP-001 | The system shall ingest available official tropical cyclone bulletins and track information from authorized public sources. | Must |
| FR-TYP-002 | The system shall display the latest available typhoon position and official forecast track on the map. | Must |
| FR-TYP-003 | The system shall display forecast uncertainty or track-cone information when provided by the source. | Should |
| FR-TYP-004 | The system shall identify Pangasinan localities potentially affected by a published forecast track or warning area. | Must |
| FR-TYP-005 | The system shall preserve the source, issue time, validity period, and original classification of each official bulletin. | Must |
| FR-TYP-006 | The system shall clearly distinguish official forecasts from ALERT-generated impact estimates. | Must |
| FR-TYP-007 | The system shall indicate stale, missing, or conflicting typhoon information. | Must |

## 23.2 Rainfall Monitoring and Forecasting

Rainfall shall be represented using millimeters (mm), with the time
interval made explicit. ALERT shall distinguish observed rainfall from
forecast rainfall and shall not combine them without labeling the
resulting value as a derived estimate.

Supported rainfall periods should include hourly, 3-hour, 6-hour,
12-hour, 24-hour, and other periods supported by the source. Accumulated
rainfall shall be calculated only from observations or forecast intervals
that are temporally compatible and sufficiently complete.

| ID | Requirement | Priority |
|---|---|---|
| FR-RAN-001 | The system shall ingest available public rainfall observations for Pangasinan. | Must |
| FR-RAN-002 | The system shall ingest available public rainfall forecasts covering Pangasinan. | Must |
| FR-RAN-003 | The system shall display rainfall values in millimeters and identify the measurement or forecast interval. | Must |
| FR-RAN-004 | The system shall calculate accumulated observed rainfall for supported periods. | Must |
| FR-RAN-005 | The system shall calculate accumulated forecast rainfall for supported future periods. | Must |
| FR-RAN-006 | The system shall retain station or grid location, source, observation/forecast time, retrieval time, and quality status. | Must |
| FR-RAN-007 | The system shall display rainfall coverage and identify areas without nearby observations or forecast coverage. | Must |
| FR-RAN-008 | The system shall detect configured heavy-rainfall thresholds and generate internal monitoring events. | Must |
| FR-RAN-009 | The system shall distinguish station measurements, satellite-derived estimates, and numerical weather forecasts. | Must |
| FR-RAN-010 | The system shall not treat missing rainfall data as zero rainfall. | Must |

## 23.3 Public-Data River Registry and Water-Level Monitoring

ALERT shall maintain a province-wide registry of rivers, streams,
waterways, watersheds, and publicly documented monitoring stations.
The system shall use existing public data only for its operational
measurements. Installing ALERT-owned IoT sensors shall not be a required
system dependency or an assumed source of data.

For each available public monitoring station, ALERT should store:

- Station identifier and official station name.
- River or waterway association, if documented.
- Geographic coordinates and administrative location.
- Measurement type (water level, stage, discharge/streamflow, or rainfall).
- Value, unit, observation time, retrieval time, and source.
- Source-defined quality flags and station status.
- Data frequency, expected update interval, and freshness status.

Water level/stage and discharge are different measurements. ALERT shall
not convert discharge into a water level unless a valid, location-
specific rating curve or approved conversion method is available.

| ID | Requirement | Priority |
|---|---|---|
| FR-RIV-001 | The system shall maintain a registry of publicly documented rivers and waterways across Pangasinan. | Must |
| FR-RIV-002 | The system shall maintain a registry of publicly accessible rainfall, river-stage, water-level, and streamflow stations. | Must |
| FR-RIV-003 | The system shall retrieve and store public river water-level observations where a permitted data service exists. | Must |
| FR-RIV-004 | The system shall retrieve and store public streamflow/discharge observations where available. | Must |
| FR-RIV-005 | The system shall display river measurements with their original units, source, station, observation time, and retrieval time. | Must |
| FR-RIV-006 | The system shall distinguish actual public observations from ALERT-generated estimates. | Must |
| FR-RIV-007 | The system shall indicate when a station has no available data or its latest data is stale. | Must |
| FR-RIV-008 | The system shall not fabricate or infer a live measured river level when no measurement is available. | Must |
| FR-RIV-009 | The system shall support river-level trend visualization using available historical observations. | Must |
| FR-RIV-010 | The system shall maintain the source's measurement datum/reference when supplied. | Must |

## 23.4 Rainfall-Based River-Level Prediction

ALERT shall include a predictive capability that estimates river response
from observed and forecast rainfall. This capability is intended to
provide useful estimates for rivers with limited public monitoring, but
its output quality depends on the availability and suitability of public
data for the relevant watershed.

The model shall consider, where available:

- Observed rainfall and forecast rainfall over the relevant watershed.
- Antecedent rainfall and estimated soil wetness/saturation.
- Watershed area, shape, slope, and elevation.
- Land cover and infiltration characteristics.
- River network, channel geometry, and drainage characteristics.
- Historical river stage or discharge observations for calibration.
- Upstream observations and time lag to downstream locations.
- Reservoir, dam, or water-control information where relevant and
  publicly available.

The system should use a staged modeling approach. Initial models may
estimate rainfall-runoff or relative runoff response. More advanced
hydrological or hydraulic models may be introduced after data and
calibration requirements are met. Machine-learning models may supplement
these models when sufficient historical training and validation data
exist.

A predicted water level in meters shall only be shown when a suitable
station-specific calibration, rating relationship, or hydraulic model
supports that unit and location. Otherwise, ALERT shall show a clearly
labeled runoff estimate, streamflow estimate, relative rise indicator,
or flood-risk category rather than inventing a precise river-stage value.

| ID | Requirement | Priority |
|---|---|---|
| FR-PRED-001 | The system shall generate rainfall-runoff estimates for configured watersheds using available observed and forecast rainfall. | Must |
| FR-PRED-002 | The system shall associate rainfall inputs with the watershed or catchment contributing to the target river location. | Must |
| FR-PRED-003 | The system shall consider antecedent rainfall when adequate historical rainfall data is available. | Must |
| FR-PRED-004 | The system shall estimate future river response over supported forecast horizons when sufficient inputs exist. | Must |
| FR-PRED-005 | The system shall generate predicted river stage in meters only when a validated location-specific relationship or model supports that output. | Must |
| FR-PRED-006 | Where stage prediction is not supportable, the system shall provide an appropriately labeled runoff, flow, relative-change, or risk estimate instead. | Must |
| FR-PRED-007 | Each prediction shall retain model name/version, input data references, issue time, forecast horizon, target location, output unit, and quality/confidence metadata. | Must |
| FR-PRED-008 | The system shall identify missing, stale, low-quality, or insufficient inputs that reduce prediction reliability. | Must |
| FR-PRED-009 | The system shall compare predictions with later public observations when available and calculate model error metrics. | Must |
| FR-PRED-010 | The system shall support model calibration and validation using historical public rainfall and river observations. | Must |
| FR-PRED-011 | The system shall not present model estimates as measured values or official agency forecasts. | Must |
| FR-PRED-012 | The system shall provide a plain-language explanation of the major factors contributing to a prediction. | Should |

## 23.5 Flood-Risk and Local Impact Assessment

ALERT shall correlate typhoon information, rainfall observations and
forecasts, river observations, model predictions, terrain, flood
susceptibility information, and exposed communities where data permits.
The resulting assessment shall be an internal ALERT risk estimate.

| ID | Requirement | Priority |
|---|---|---|
| FR-FLD-001 | The system shall calculate internal flood-risk assessments using available rainfall, river, terrain, and hazard-susceptibility data. | Must |
| FR-FLD-002 | The system shall identify potentially affected cities, municipalities, barangays, and river-adjacent areas using approved geographic datasets. | Must |
| FR-FLD-003 | The system shall estimate possible timing and severity of river response when the model supports such estimates. | Should |
| FR-FLD-004 | The system shall display the evidence, data age, model version, and limitations behind each flood-risk assessment. | Must |
| FR-FLD-005 | The system shall support configurable risk thresholds reviewed by qualified disaster-risk personnel. | Must |
| FR-FLD-006 | The system shall not automatically issue an official evacuation order. | Must |

## 23.6 Prediction Display and User Communication

Every predicted value shall be visually and textually differentiated from
observations. The user interface shall show labels such as "Observed",
"Forecast", "Model Estimate", and "Unavailable". It shall show the
prediction issue time and target period. Confidence or uncertainty shall
be displayed only when the model produces a defensible measure; otherwise
the interface shall explain that confidence has not been quantified.

# 24. Free and Public Data Integration Policy

## 24.1 Mandatory Policy

ALERT shall use existing public data sources and services that can be
accessed without mandatory subscription fees or recurring payments for
essential production functionality. The system shall not depend on a
paid API for a critical monitoring or prediction feature.

"Publicly viewable" does not automatically mean "available through a
free API" or "permitted for automated reuse". Before implementation,
each source must be checked for:

- Official access method (documented API, feed, downloadable dataset,
  or authorized data-sharing process).
- Fees, registration, authentication, rate limits, and usage quotas.
- Terms of use, attribution, redistribution, and commercial/operational
  use restrictions.
- Data format, geographic coverage, resolution, update frequency, and
  historical availability.
- Reliability, maintenance status, and provider support/contact route.

If a source is only viewable through a website and does not authorize
automated extraction, ALERT shall not scrape it without permission. An
approved manual import or formal data request may be considered where
appropriate.

## 24.2 Candidate Public Sources (Validation Required)

The following are candidate sources, not guaranteed integrations. Their
current endpoints, terms, data coverage, and automated access must be
verified during technical discovery:

| Candidate source | Potential use | Validation required |
|---|---|---|
| PAGASA | Official tropical cyclone bulletins, rainfall/weather forecasts, flood bulletins and available hydrometeorological information | Confirm machine-readable access, coverage, update frequency, and reuse conditions for each dataset. |
| DOST-ASTI Philippine Sensors | Public rainfall and water-level monitoring station observations | Confirm accessible data endpoint, station coverage, historical data, update frequency, and usage terms. |
| PAGASA FloodCaster / flood information services | River-basin forecasts, water levels, streamflow, and flood-related model outputs where available | Confirm whether the required outputs are publicly accessible for Pangasinan and whether an API/feed or authorized data-sharing mechanism exists. |
| DPWH streamflow information | Historical or available streamflow station observations | Confirm data access method, station locations, temporal coverage, and reuse terms. |
| GeoRiskPH / HazardHunterPH | Hazard and susceptibility reference information | Confirm downloadable or service-based access and licensing/attribution requirements. |
| Open-Meteo | Supplemental weather and precipitation forecasts | Verify applicable free-tier terms, request limits, attribution, and suitability for the intended deployment. |
| USGS | Supplemental global earthquake information | Use only for relevant hazard coverage; not a substitute for Philippine official warnings. |
| NASA FIRMS | Satellite fire/thermal anomaly information | Verify account/API requirements, rate limits, and attribution. |
| GDACS | Supplemental international disaster alerts | Verify coverage, feed/API terms, and relevance to local operations. |

Official Philippine agency sources shall take precedence for official
warnings affecting the Philippines. International providers may be used
as supplemental data sources and shall never override an official
Philippine warning.

## 24.3 Integration Architecture Requirements

- Each provider shall be implemented behind a provider-specific adapter
  that maps external formats into ALERT's normalized internal models.
- Provider-specific code shall not be embedded in core prediction or
  notification business logic.
- Each observation and forecast shall retain provider provenance.
- Connectors shall implement configurable polling, caching, rate
  limiting, retry with backoff, timeout handling, and failure logging.
- The system shall avoid unnecessary repeated requests and respect
  provider limits.
- Data-source health and last successful update shall be visible to
  administrators.
- Provider replacement or addition shall not require redesigning the
  core river, rainfall, or alert modules.
- If a provider becomes unavailable, ALERT shall show the last valid
  data with a stale indicator and shall not silently treat it as current.

| ID | Requirement | Priority |
|---|---|---|
| NFR-API-001 | The system shall not require paid APIs or recurring API subscriptions for essential production functionality. | Must |
| NFR-API-002 | Every external data integration shall comply with documented provider terms, rate limits, and attribution requirements. | Must |
| NFR-API-003 | The system shall retain source provenance and timestamps for imported data and predictions. | Must |
| NFR-API-004 | The system shall use caching, rate limiting, retry policies, and provider-independent adapters. | Must |
| NFR-API-005 | The system shall provide a documented fallback or degraded-mode behavior when a provider is unavailable. | Must |

# 25. Additional Logical Data Model Requirements

The existing database schema shall be extended with the following logical
entities. Final physical schema and spatial indexing shall be completed
during detailed database design.

## 25.1 AdministrativeAreas

Stores province, city/municipality, and barangay hierarchy. Fields should
include identifier, official code, name, administrative level, parent
area, boundary geometry, source, dataset version, and update timestamp.

## 25.2 Watersheds

Stores watershed and sub-basin reference data. Fields should include
identifier, name, parent watershed, area in square kilometers, boundary
geometry, elevation/slope metadata where available, source, dataset
version, and update timestamp.

## 25.3 Rivers

Stores river and waterway reference data. Fields should include
identifier, official or commonly used name, geometry, watershed
reference, upstream/downstream relationships where known, administrative
areas intersected, source, and dataset version.

## 25.4 MonitoringStations

Stores public monitoring station metadata. Fields should include
identifier, provider station code, station name, station type, measured
parameter, river/watershed association, coordinates, administrative
area, measurement unit, expected update interval, source, status, and
metadata update time.

## 25.5 HydrologicalObservations

Stores observed river stage/water level, streamflow/discharge, or other
hydrological measurements. Fields should include station reference,
parameter, numeric value, unit, observation time, retrieval time,
quality flag, source record identifier, and provenance reference.

## 25.6 RainfallObservations

Stores observed rainfall. Fields should include source/station or grid
reference, location, rainfall amount, unit (normally mm), accumulation
period, observation time, retrieval time, quality status, and provenance.

## 25.7 RainfallForecasts

Stores forecast precipitation by location or grid cell, forecast issue
time, valid interval, amount, unit, provider, model/run identifier where
available, and provenance.

## 25.8 HydrologicalPredictions

Stores model-generated river or watershed predictions. Fields should
include target river/station/watershed, predicted parameter, predicted
value, unit, forecast valid time, prediction issue time, model identifier
and version, input dataset references, quality/confidence metadata,
limitations, and validation status.

## 25.9 PredictionModelRuns

Stores model execution records, including model version, configuration,
input data window, execution time, status, output reference, and error
summary.

## 25.10 ModelValidationResults

Stores comparison between predictions and later observations, including
target station, parameter, prediction horizon, predicted value,
observed value, error, metric, evaluation period, and model version.

## 25.11 Data Quality and Provenance

All observation, forecast, and prediction records shall be traceable to
source and retrieval information. The system shall preserve units and
measurement definitions. It shall not combine measurements with
incompatible units, datums, time intervals, or spatial resolutions
without an explicit and validated transformation.

# 26. Updated MVP Delivery Sequence

The province-wide scope and predictive hydrology capability shall be
implemented incrementally. The initial release shall not claim complete
river-level coverage until the public data inventory demonstrates it.

### Phase 1 — Province-Wide Geographic Foundation

- Load authoritative Pangasinan province, city/municipality, and
  barangay boundaries.
- Establish geographic identifiers and administrative hierarchy.
- Create initial river, watershed, and station registries from verified
  public datasets.
- Prioritize Bolinao, Anda, Bani, Sual, Mabini, Alaminos City, and nearby
  municipalities for data inventory and validation.

### Phase 2 — Public Data Inventory and Integration

- Audit candidate PAGASA, DOST-ASTI, DPWH, GeoRiskPH, and supplemental
  provider datasets.
- Document access method, terms, coverage, update frequency, and
  history availability.
- Implement only authorized free/public integrations.
- Normalize rainfall, typhoon, river-stage, and streamflow records.
- Implement provenance, data quality, freshness, caching, and connector
  health monitoring.

### Phase 3 — Monitoring Dashboards

- Display official typhoon bulletins and forecast tracks when available.
- Display observed and forecast rainfall with clear time intervals.
- Display public river station readings and historical trends.
- Display gaps in station and watershed coverage.
- Clearly label measured, forecast, estimated, stale, and unavailable
  information.

### Phase 4 — Rainfall-Runoff and River Prediction Pilot

- Select pilot watersheds with sufficient public rainfall and river
  observations.
- Assemble historical rainfall and hydrological datasets.
- Develop a baseline rainfall-runoff model.
- Calibrate and validate predictions against observed river records.
- Only display predicted stage in meters for locations where the model
  supports a defensible stage estimate.
- Record model version, inputs, forecast horizon, and validation error.

### Phase 5 — Province-Wide Flood-Risk Assessment

- Extend validated models to additional watersheds as data permits.
- Correlate rainfall forecasts, river observations, predictions, and
  approved flood susceptibility datasets.
- Identify potentially affected administrative areas.
- Configure risk thresholds with qualified disaster-risk stakeholders.

### Phase 6 — Automated Alerts and Response Workflows

- Generate internal notifications from validated thresholds and official
  source advisories.
- Route notifications by geographic relevance and role.
- Preserve approval, escalation, and acknowledgment workflows.
- Keep official warnings distinct from ALERT-generated predictions.

### Phase 7 — Validation and Operational Readiness

- Conduct historical replay and forecast hindcast testing.
- Evaluate prediction error by watershed and forecast horizon.
- Test missing data, stale feeds, provider outages, and conflicting
  observations.
- Obtain CDRRMO and relevant provincial/municipal stakeholder review.
- Document geographic and prediction coverage limitations before
  production acceptance.

# 27. Additional Acceptance Criteria for Version 1.1

The expanded requirements shall not be considered accepted until:

1. The geographic database can represent all cities, municipalities,
   and barangays in Pangasinan using an approved boundary dataset.
2. The system can register rivers, watersheds, and public monitoring
   stations with source and dataset provenance.
3. At least one authorized public rainfall data source has been
   integrated and its update/freshness behavior tested.
4. Available public river-stage or streamflow data can be displayed with
   its original units, station, source, and timestamps.
5. The interface clearly distinguishes observed values, forecasts, and
   model-generated estimates.
6. A rainfall-runoff pilot has been calibrated and evaluated against
   historical observations for at least one selected watershed before
   its predictions are used operationally.
7. Prediction errors and limitations are visible to authorized users.
8. No unsupported precise river-stage value is shown for a river without
   adequate data or a validated model.
9. The system operates without mandatory paid API subscriptions for its
   essential production monitoring and prediction functions.
10. Provider outages and stale data are visibly represented and do not
    generate misleading normal-condition indicators.

------------------------------------------------------------------------

## End of Document

**ALERT -- Alaminos City Emergency Response Technology**\
*Pangasinan-Wide Disaster Monitoring, Typhoon and Rainfall Analysis,\
River-Level Prediction, Early Warning, and Emergency Response Coordination*

