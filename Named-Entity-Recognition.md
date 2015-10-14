To be able to accomplish the task, first I had to come up with a definition of a true match. I have defined taken a true match between two NERNodes to be the case when they have the same named entity tag, and the same word form, and implemented the `isExactMatch` in [NERNode](../../blob/master/src/main/java/edu/emory/mathcs/nlp/component/ner/NERNode.java) as follows:

````java
	public boolean isExactMatch(NERNode target){//same NamedEntityTag + same WordFrom
		if(!this.isNamedEntityTag(target.getNamedEntityTag()))
			return false;
		else if (!this.getWordForm().equals(target.getWordForm()))
				return false;
		else return true;//TODO
	}


```

The F1 score is then computed as follows:


```java
package edu.emroy.mathcs.nlp.component.ner;

import java.util.Arrays;
import edu.emory.mathcs.nlp.component.ner.NERNode;

public class NERtest {

	public double getF1(NERNode[] gold, NERNode[] sys) {
		int true_positive = 0;
		boolean crossed[] = new boolean[gold.length];
		Arrays.fill(crossed, false);
		for (NERNode sysNode : sys) {
			for (int i = 0; i < gold.length; i++) {
				if ((!crossed[i]) && (sysNode.isExactMatch(gold[i]))) {
					true_positive++;
					crossed[i] = true;
					break;
				}

			}

		}
		double precision = true_positive / sys.length;
		double recall = true_positive / gold.length;
		double f1_score = 2 * (precision * recall) / (precision + recall);

		return f1_score;
	}

}



```