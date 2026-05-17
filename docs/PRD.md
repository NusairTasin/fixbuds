Product Requirements Document (PRD): Fixbuds
Author: Nusair Ahmed Chowdhury
Last Updated: 2026-05-18

1. Product Overview

1.1 Problem Statement
    Individuals and students frequently struggle to find reliable local repair services with transparent pricing.Finding a technician often requires physical visiting multiple shops to get quotes, which is time consuming and inefficient. 

1.2 The solution
    Fixbuds is a streamlined, centralized web marketplace that connects users with repair technicians. It allows users to digitally submit repair requests with photos. Local technicians can view these requests and submit competitive bids or quotes. The users can review and accept the bid that best fits their budget and needs.

2. Targent Audience & Personas
    Persona 1: The Customer (Standard user)
        Needs: A smooth and reliable way to submit a broken item, receive multiple price quotes without leaving their house and track the repair progress once a quote is accepted.
    Persona 2: The Fixed (Technician)
        Needs: A centralized board to find local repair jobs, a simple way to submit bids and a dashboard to manage the jobs they have won.

3. Core Features

3.1 Use Authentication
    -Users can signup and login using email and password.
    -Users can logout and manage basic profile settings.

3.2 Request Submission Form
    

3.3 Bidding & Counter-Offer Negotiation


3.4 Active Job Management


3.5 Two-way Review System


4. Non-Functional Requirements

4.1 Tech Stack
    -Frontend & API: Tanstack Start
    -Backend & Database: Supabase (PostgreSQL, Auth, Storage)
    -Styling: Tailwind CSS

4.2 Performance & COnstraints
    -The application must be fully responsive
    -Image uploads must be compressed or restricted to a maximum of 5MB per file to save storage

5. Future Scope
    -In-app messaging between Customer and Worker
    -Online payment integration
    -Email/SMS notifications for status changes