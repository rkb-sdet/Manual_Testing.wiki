# What is Software Testing?

```mermaid
graph TD
  ST["Software Testing"] --> S["Software"]
  ST["Software Testing"] --> T["Testing"]
  S --> Sdesc["The software is a set of computer programs, written with an intention to operate a computer and other related devices.</b><br/><br/><br/>Examples for Software: Browsers, Web Applications, Operating Systems and many more. Even the page, you are reading now is part of a Software."]
  T --> Testing[The purpose of testing a Software is to find out the mistakes made by developers while developing the code for it. Hence the purpose of testing a Software is to find out the defects in the Software.]

```

<p>Before understanding what is Software Testing, we have to first understand what is meant by the word Testing. Lets first understand the meaning of the word Testing in the real world. As humans, we generally Test something to find out whether it is working or not.<p>

</p>Example for Testing: Let’s say you have brought a new Television and successfully got it installed at your home. After getting it installed, without any delay, you will first check whether your new Television is working or not. The process of checking whether your new Television is working or not is nothing but Testing. You have tested whether your new TV is working or not.</p>

## But, why do we Test?
<p>We generally check or test something to find out whether there are any defects in the Product. In the above example, we have tested the Television (TV) to find out whether by chance you have received a defective piece. And have just thought of returning it, if you find any defects in the recent brought TV.</p>

<p>In this TV example, the TV selling companies will not just test whether the TV is turning off and on, but also check very complex scenarios with more experience and expertise (Few of them are mentioned in the User Guide that generally comes along with TV). Hence the reality of Testing differs from the normal person Testing it.</p>

<p>Here the mindset differs, i.e. The normal person testing the TV will test the TV at a high level and won’t worry until any complex problems pops up. Where as the professional Tester at the TV company who is Testing these TV before delivering to the customer, which check the TVs in all cases with an intention of not missing any problems before delivering them to the customers.</p>

## So, what is a Software Testing then? 
<p>Instead of performing testing on a  new Television, if you are performing Testing on a Software, it is known as a <b>Software Testing</b>.  Hence in Software Testing, you will check whether your Software is working properly or not.</p>

OK, but what is a <b>Software</b>?

<p>The software is a set of computer programs, written with an intention to operate a computer and other related devices.</p>
<b>Examples for Software:</b> Browsers, Web Applications, Operating Systems and many more. Even the page, you are reading now is part of a Software.

## What is the purpose of testing a Software?

<p>The purpose of testing a Software is to find out the mistakes made by developers while developing the code for it. Hence the purpose of testing a Software is to find out the defects in the Software.</p>

## Who generally tests the Software?

<p>In straight words, its the job of a <b>Software Tester</b> who is specifically assigned to a Project in-order to test the Software. Hence the role of a Software Tester is to test Software. While the developer is busy in developing the code for a Software, a Software Tester will specifically test the Software to check whether the Software developed by the developers is working without any defects.</p>

## What is the purpose of finding defects in a Software?

<p>Software Tester is generally assigned to a Project, in order to test a Software before it gets released into the market. If any Software is released into the market without performing any testing, there is a good chance that the Software may contain defects.</p>

<p>Let’s say an online banking Software is released into the market without performing any testing on it and unfortunately there are some defects in the developed Software. The online banking Software is displaying wrong account balance in the user’s account. When any real time user, comes across such kind of defects, the below things may happen:</p>

- He will lose faith in this online banking software
- Raises a case against the bank
- Moves to another bank, as the things the quality of Software provided by the current bank is bad

So the purpose of finding defects in a Software is to improve the quality of the Software by removing the defects from it before it gets released into the market.

## But, how do you find defects in a Software?

<p>The main purpose of Software Testing is to test whether the Software is working as expected and is defect free. But, we need to know how the testers identify defects in a Software. Software Testers <b>verifies</b> and <b>validates</b> the Software, in order to find the defects.</p>

## What is verification?

<p><b>Verification</b> is the process of checking whether the Software developed by the developers is according to the business requirements and needs. i.e. To check whether the developers have developed a Software as specified by the business clients.</p>

In General, development team assigned to develop the project will be provided with a document containing all the requirements that business clients are expecting in the Software. We generally call this document as a <b>Requirements Specification Document</b>.

As Testers, we also collect this document from the developers to check whether the Software developed by the developers is developed according to the requirements specified in the document. This process is known as Verification. Hence verification is the process of checking whether the Software is developed according to the requirements.

Real world example to understand Verification: Let’s say you have purchased a TV and are testing it using the User Guide which generally comes along with the TV. It’s not about testing whether you are able to turn on and turn off the TV. User guide may include many things like connecting the VGA cable, Setting different modes, Operating with a remote and without a remote and the list goes on. So you can perform <b>Verification</b> on TV, by checking whether all the things specified in the User Guide are working. No doubt, you have to perform a large number of verification checks. When you are done with all the checks and have not observed any defects during the check, then you certify that the quality of your newly purchased TV is good.

In Software Testing, <b>Requirements Specification Document</b> is similar to the User Guide in the above example. Hence verification is the process of checking whether all the requirements specified in the Requirements Specification Document are developed properly in the Software under test.

If <b>Software Testers</b> find any of the requirement in the Requirements Specification Document that is not developed properly in the Software under test, a defect will be reported by the testers and developers needs to fix it.

Example for verification in terms of Software Testing: let’s say if it is specified in the Requirements Specification Document to create a button with text “Submit” on the Login page. Developers in a hurry have developed a button with text “Summit”. When they provided this Login page for Software Testers to test, Testers will validate the functionality of the Login page against the Requirements Specification Document and have identified a defect that the text on the “Submit” button is wrongly spelled as “Summit”. Developers will fix this defect, which got resulted out of Validation checks performed by the Testing team.

## What is validation?

Though the Software got developed as specified in the requirements document, we as testers have to perform <b>Validation</b> checks on the Software apart from the <b>Verification</b> checks. <b>Validation</b> is the process of checking whether the Software developed by the developers has met the end users needs or not.

Example of Validation in terms of Software Testing: Let’s say, the developers properly followed the Requirements Specification Documents and have correctly developed the “Submit” button on the Login page without any spelling mistakes. Developers have given the Login page to testers for testing to identify any defects. Software Testers have first performed the verification check and have not found any defects as all the requirements got properly implemented and hence <b>passed the Verification checks</b>. Tester assumes for a while that, he is an end user of the Software and tries to check various operations that an end user generally performs. But, when the Tester tried to click on the “Submit” button on the Login page as part of Validation check, he/she has observed that the “Submit” button is not working and hence login is not happening. This kind of checks falls into Validation process. Testers report a defect based on the Validation check and developer later fixes it. Hence validation is the process of checking whether the end user is able to use the Software.

### Conclusion:

Software Testing is the process of <b>verifying</b> and <b>validating</b> whether the software program works as expected. And the purpose of Software Testing is to find the defects in Software, with an intention of improving the quality of the Software before it gets released into the market.