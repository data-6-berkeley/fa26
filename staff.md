---
layout: page
title: "&#x1F9D1;&#x200D;&#x1F3EB; Staff"
description: A listing of all the course staff members.
nav_order: 4
---

{: .warning }
⚠️ This content is archived and retained exclusively for reference. [Find current offerings.](https://data6.org/)

# Staff

## Instructors

{% assign instructors = site.staffers | where: 'role', 'Instructor' %}
{% for staffer in instructors %}
{{ staffer }}
{% endfor %}

{% assign head_teaching_assistants = site.staffers | where: 'role', 'Head Teaching Assistant' %}
{% assign num_head_teaching_assistants = head_teaching_assistants | size %}
{% if num_head_teaching_assistants != 0 %}
## Head Teaching Assistants

{% for staffer in head_teaching_assistants %}
{{ staffer }}
{% endfor %}
{% endif %}

{% assign teaching_assistants = site.staffers | where: 'role', 'Teaching Assistant' %}
{% assign num_teaching_assistants = teaching_assistants | size %}
{% if num_teaching_assistants != 0 %}
## Teaching Assistants

{% for staffer in teaching_assistants %}
{{ staffer }}
{% endfor %}
{% endif %}

{% assign tutors = site.staffers | where: 'role', 'Tutor' %}
{% assign num_tutors = tutors | size %}
{% if num_tutors != 0 %}
## Tutors

{% for staffer in tutors %}
{{ staffer }}
{% endfor %}
{% endif %}

{% assign readers = site.staffers | where: 'role', 'Reader' %}
{% assign num_readers = readers | size %}
{% if num_readers != 0 %}
## Readers

{% for staffer in readers %}
{{ staffer }}
{% endfor %}
{% endif %}

{% assign academic_interns = site.staffers | where: 'role', 'Academic Intern' %}
{% assign num_academic_interns = academic_interns | size %}
{% if num_academic_interns != 0 %}
## Academic Interns

{% for staffer in academic_interns %}
{{ staffer }}
{% endfor %}
{% endif %}
