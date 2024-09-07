# Domain Model For KU Polls

## Iteration 1

![](https://private-user-images.githubusercontent.com/115664618/365361744-1f96cf99-1a17-45d6-9ca2-6cb4bcc53938.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjU3MDYyODEsIm5iZiI6MTcyNTcwNTk4MSwicGF0aCI6Ii8xMTU2NjQ2MTgvMzY1MzYxNzQ0LTFmOTZjZjk5LTFhMTctNDVkNi05Y2EyLTZjYjRiY2M1MzkzOC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwOTA3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDkwN1QxMDQ2MjFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT05NzRjODZmMjdiNWQxYzA2MGQ2NTJhM2EzMWIzM2NlMzUwNDExNTEwN2FkYjQyZWJiM2ZjOGIwMWE0MjBkY2E4JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.yjuj0GG8jn4xSAldfpLHRsg-VBahuQfI1yMdN0IYG2I)

### Question Class
This class represents the question entity.

### Choice Class
This class represents the choice entity. One question may have many choices, thus this class has the one-to-many relationship with the Question Class.

### Vote
Vote is a view type object that keep track of the vote count for each choice.

## Iteration 3

![](https://private-user-images.githubusercontent.com/115664618/365361848-dd2d36ad-4032-4aa0-a196-fd8830980c29.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjU3MDYzNjAsIm5iZiI6MTcyNTcwNjA2MCwicGF0aCI6Ii8xMTU2NjQ2MTgvMzY1MzYxODQ4LWRkMmQzNmFkLTQwMzItNGFhMC1hMTk2LWZkODgzMDk4MGMyOS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwOTA3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDkwN1QxMDQ3NDBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hMzBjNzJjZjJlYTBlNWVhMmU4ZjA1MTg5Mzk4YzgxZTdkN2YyMWY5YzYzN2VjZmVkNGU1NGIxOGJmY2U0Mzk2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.mkWNuFXkM3JOqMetRTjD_JzvdWDjjrfYP0UGdL0eRAs)

### New Model adds functionality to count vote.
The domain model for our polling application consists of three main classes: Question, Choice, and Vote. The Question class represents a poll question, the Choice class represents possible answers to the question, and the Vote class tracks individual user votes for each choice.

### Counting votes for a choice
```
def votes(choice: Choice) -> int:
    """Return the total number of votes for a choice."""
    return Vote.objects.filter(choice=choice).count()
```