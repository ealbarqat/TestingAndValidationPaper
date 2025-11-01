# Yesterday, My Program Worked. Today, It Does Not. Why?
## A Presentation on Delta Debugging

**Andreas Zeller's Approach to Isolating Failure-Inducing Changes**

---

## Slide 1: Title and Introduction

**Yesterday, My Program Worked. Today, It Does Not. Why?**

- **Author:** Andreas Zeller
- **Conference:** ESEC/FSE 1999
- **Topic:** Systematic approach to finding why programs break
- **Presented by:** Nabila Waheed & Esraa Albaraqat

**The Common Problem:**
- Your code worked yesterday
- You made some changes
- Now it's broken
- **Why?** Which change caused the failure?

---

## Slide 2: The Problem Statement

**Real-World Scenario:**

1. You have a working program version (V1)
2. You make multiple changes to create new version (V2)
3. V2 fails or produces incorrect results
4. **Challenge:** Which specific change caused the failure?

**Traditional Approach:**
- Manual inspection of all changes
- Time-consuming and error-prone
- Often requires guessing
- Difficult with many changes

---

## Slide 3: What is Delta Debugging?

**Definition:**

Delta debugging is a **systematic method** to isolate the **minimal set of changes** that cause a program to fail.

**Key Idea:**
- Test different subsets of changes
- Narrow down to the exact change(s) causing failure
- Automated and systematic approach

**Goal:**
Find the **smallest possible change** that makes the program fail.

---

## Slide 4: How Delta Debugging Works

**The Algorithm (Simplified):**

1. **Start:** You have a set of changes (delta) between working and failing version
2. **Test subsets:** Try different combinations of changes
3. **Isolate:** 
   - If a subset causes failure → problem is in that subset
   - If a subset works → problem is in the other changes
4. **Repeat:** Continue dividing until you find the minimal failure-inducing change

**Binary Search Approach:**
- Similar to binary search in sorted arrays
- Systematically eliminates possibilities
- Guarantees finding the problem change

---

## Slide 5: Step-by-Step Example

**Example Scenario:**

**Changes made:**
- Change A: Modified function X
- Change B: Added new variable
- Change C: Updated loop condition
- Change D: Changed file I/O
- Change E: Modified error handling

**Process:**
1. Test changes A+B+C → **FAIL**
2. Test changes A+B → **PASS**
3. Test change C alone → **FAIL** ✓ **Found it!**

Change C (updated loop condition) is the failure-inducing change.

---

## Slide 6: Key Concepts

**Assumptions Needed:**

1. **Test Case:** Must have a test that reproduces the failure
2. **Deterministic:** The failure must be reproducible
3. **Testable:** Must be able to test program with different change subsets
4. **Isolation:** Changes can be applied independently

**Not Required:**
- Understanding the code deeply
- Knowing what changes do
- Manual code inspection

---

## Slide 7: Advantages

**Why Delta Debugging is Useful:**

✓ **Systematic:** No guessing involved
✓ **Automated:** Can be done by computers
✓ **Efficient:** Finds problem faster than manual search
✓ **Minimal:** Identifies smallest possible problem change
✓ **General:** Works for any type of program failure
✓ **Scalable:** Works with many changes

**Real Impact:**
- Saves developer time
- Reduces debugging frustration
- Helps in large codebases

---

## Slide 8: Limitations and Challenges

**When Delta Debugging May Not Work:**

**1. Non-deterministic Failures**
- If failure happens randomly
- Can't reliably test subsets

**2. Interdependent Changes**
- Changes depend on each other
- Can't test them separately

**3. Complex Setup**
- Hard to set up test environment
- Expensive to run tests repeatedly

**4. No Clear Test Case**
- Can't reproduce the failure consistently
- Need reliable test to verify subsets

---

## Slide 9: Real-World Applications

**Where Delta Debugging is Used Today:**

1. **Version Control Systems**
   - Git bisect uses similar principles
   - Finding which commit introduced a bug

2. **Continuous Integration**
   - Automated testing of change subsets
   - Faster failure identification

3. **Debugging Tools**
   - Integrated into modern IDEs
   - Automated bug isolation

4. **Regression Testing**
   - Finding what change broke existing features
   - Systematic test case minimization

---

## Slide 10: Practical Example: Git Bisect

**Similar Concept in Practice:**

```bash
git bisect start
git bisect bad  # Current version fails
git bisect good <commit>  # Known good version
# Git automatically tests middle commits
# Continues until finding the bad commit
```

**Why This Works:**
- Uses same binary search principle
- Systematically narrows down problem
- Fully automated process

**Connection to Delta Debugging:**
- Same fundamental approach
- Testing subsets to isolate problem
- Delta debugging generalizes this idea

---

## Slide 11: Impact on Software Engineering

**Historical Significance:**

- **1999:** Paper introduced systematic debugging approach
- **2000s:** Concept adopted in various tools
- **Today:** Widely used in modern software development

**Key Contributions:**

1. **Automation:** Made debugging systematic and automatable
2. **Efficiency:** Reduced time to find bugs
3. **Reliability:** Less dependent on developer intuition
4. **Foundation:** Basis for many modern debugging techniques

---

## Slide 12: Research Extensions

**How the Field Has Evolved:**

- **Hierarchical Delta Debugging:** Handling complex changes
- **Program Slicing:** Finding relevant code portions
- **Fault Localization:** Pinpointing exact code lines
- **Automated Testing:** Generating minimal test cases

**Modern Applications:**
- AI-assisted debugging
- Automated code review
- Test case minimization
- Failure reproduction

---

## Slide 13: Takeaway Points

**Key Lessons:**

1. **Systematic > Random:** Methodical approach beats guessing
2. **Automation Helps:** Computers can debug systematically
3. **Start Broad, Narrow Down:** Test subsets to isolate problems
4. **Minimal Changes Matter:** Smaller changes are easier to fix
5. **Reproducibility is Key:** Need reliable tests to make this work

**For Developers:**
- Use systematic approaches when debugging
- Automate repetitive debugging tasks
- Write tests that can isolate problems
- Think in terms of change subsets

---

## Slide 14: Conclusion

**Summary:**

- Delta debugging provides a **systematic method** to find failure-inducing changes
- Uses **binary search approach** to efficiently isolate problems
- Has **significant impact** on modern software debugging practices
- **Limitations exist** but approach is widely applicable

**Final Thoughts:**

The question "Yesterday, My Program Worked. Today, It Does Not. Why?" is common in software development. Delta debugging offers a **practical solution** to this everyday problem, making debugging more systematic and efficient.

---

## Slide 15: References and Questions

**Primary Reference:**

Zeller, A. (1999). "Yesterday, My Program Worked. Today, It Does Not. Why?" In *ESEC/FSE-7: Proceedings of the 7th European Software Engineering Conference held jointly with the 7th ACM SIGSOFT International Symposium on Foundations of Software Engineering*, pages 253-267. Springer-Verlag.

**Further Reading:**
- Zeller, A. & Hildebrandt, R. (2002). "Simplifying and Isolating Failure-Inducing Input"
- Delta debugging implementations in modern tools
- Git bisect documentation

**Questions?**

Thank you!

---

## Presentation Notes for Speaker

**Timing Guide (15-20 minutes):**

- **Slides 1-2:** 2 minutes (Introduction and problem)
- **Slides 3-4:** 3 minutes (Concept explanation)
- **Slides 5-6:** 3 minutes (Example and concepts)
- **Slides 7-8:** 3 minutes (Advantages and limitations)
- **Slides 9-10:** 3 minutes (Applications and examples)
- **Slides 11-12:** 2 minutes (Impact and extensions)
- **Slides 13-15:** 2-4 minutes (Summary and Q&A)

**Key Points to Emphasize:**

1. The problem is very common and frustrating for developers
2. Delta debugging is simple in concept but powerful in practice
3. It's already being used in tools developers know (like Git)
4. The approach is systematic and can be automated
5. Limitations exist but don't prevent widespread use

**Delivery Tips:**

- Use simple language (avoid jargon when possible)
- Connect to real-world scenarios students can relate to
- Emphasize the practical value over theoretical complexity
- Prepare examples relevant to your audience's experience level
- Be ready to explain binary search concept if needed

