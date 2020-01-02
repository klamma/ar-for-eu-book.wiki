The table of content displays badges behind each chapter to indicate its status.

## Concept

Each chapter passes through the following five writing stages:

| Badge | Status |
| --- | --- |
| <img src="https://github.com/klamma/ar-for-eu-book/blob/master/assets/badges/todo.svg" alt="todo" height="18px" />  | Work on the chapter has not yet started. Be the first to contribute! |
| <img src="https://github.com/klamma/ar-for-eu-book/blob/master/assets/badges/outline.svg" alt="outline" height="18px" /> | This chapter is in a planning phase where content is structured by headlines and bulletpoints. Contribute additional information or start transforming the bulletpoints to text. |
| <img src="https://github.com/klamma/ar-for-eu-book/blob/master/assets/badges/inProgress.svg" alt="in progress" height="18px" /> | Authors are currently adding text to this chapter. |
| <img src="https://github.com/klamma/ar-for-eu-book/blob/master/assets/badges/review.svg" alt="in review" height="18px" /> | The chapter is currently under review. You can contribute feedback to this chapter. |
| <img src="https://github.com/klamma/ar-for-eu-book/blob/master/assets/badges/complete.svg" alt="complete" height="18px" /> | The content of this chapter is complete and has passed the review. If new changes are made, the chapter's status is reset to "in progress". |

## Adding the Prepared Status Badges
The listed pre-made badges can be added to any chapter or markdown page in the project with the following two steps:

1. Make sure that at the top of the content section (underneath the [information block](https://github.com/klamma/ar-for-eu-book/wiki/Chapters#information-block)) the include for the automated relative links is present:
  ```{% include autoRelativePath.html %}```
2. Add the include for the badge at the place where the badge should appear:

   ```{% include badge.html base=pathToRoot badgeName="complete" %}```

   You can change the `badgeName` attribute to get the different badges.
   The possible badge names are:
   - todo
   - outline
   - inProgress
   - review
   - complete