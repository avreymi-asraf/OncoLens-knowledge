---
type: source
kind: code
origin: "Zhiheng Xi, Jixuan Huang, Chenyang Liao et al."
published: 2025-09-10
captured: 2026-12-27
location: "https://github.com/WooooDyy/AgentGym/tree/d014732"
version: "commit d014732, the one that AgentGym-RL 82402a9 names as its submodule"
read: "partial (search environment and its scorer; the reward that the other four environments pass on)"
route: file
---
# AgentGym: the search environment and its reward in the code

## Notes
**What it is and what it can establish:** What the search agent may do, what it gets back, when an attempt ends and what it is paid.

**Where it got its information:** first-hand: the authors' code, printed by git.

**Limits:** Read, not run. The training code reaches this server over HTTP; that the paper's runs used this version is an assumption, supported by figure 20 of [[sources/agentgym-rl-paper]], which shows "Incorrect" followed by more turns.

**Our reading:**
- A turn is a thought and then one search or one answer. A search returns three passages. The whole conversation stays in the context.
- A wrong answer gets "Sorry, your answer is incorrect. Please try again." and the attempt goes on. It ends at an exact match, or when the turns run out.
- The payment is 1 for an exact match after normalizing, and 0 for all else: the scores for form are all 0 by default.
- In BabyAI and SciWorld the environment's running score is passed on, in TextCraft its reward, in WebArena the reward only at the end.
- In SciWorld the number of a task fixes its kind and its variation, so the same number in training and test is the same task.

**Left out:** The retriever, the server, the other environments.

## Text

$ git show d014732:agentenv-searchqa/agentenv_searchqa/env_wrapper.py | sed -n '30,48p'
TEST_ITEM_RANGE = {
    "nq": (0, 3610),
    "triviaqa": (3610, 14923),
    "popqa": (14923, 29190),
    "hotpotqa": (29190, 36595),
    "2wikimultihopqa": (36595, 49171),
    "musique": (49171, 51588),
    "bamboogle": (51588, 51713),
}

TRAIN_ITEM_RANGE = {
    "nq": (51713, 130881),
    "hotpotqa": (130881, 221328),
}

ITEM_RANGE = {
    "test": (0, 51713),
    "train": (51713, 221328),
}

$ git show d014732:agentenv-searchqa/agentenv_searchqa/env_wrapper.py | grep -n -A67 'def step'
125:    def step(self, env_idx, response: str):
126-        """
127-        Perform a step in the environment with the given action.
128-        Input:
129-            env_idx: the index of the environment
130-            action: a string in the format "<search> query </search>" or "<answer> answer </answer>"
131-        Output:
132-            observation: the observation after taking the action
133-            reward: the reward received after taking the action
134-            done: whether the episode is done
135-            info: additional information (not used here)
136-        Raises:
137-            ValueError: if the action is not a valid string format
138-        """
139-        self._check_env_idx(env_idx)
140-        reward = 0
141-        done = False
142-        observation = ""
143-
144-        if isinstance(response, str):  # for llm output
145-            pattern = r"<(search|answer)>(.*?)</\1>"
146-            match = re.search(pattern, response, re.DOTALL)
147-            if match:
148-                content = match.group(2).strip()
149-                action = match.group(1)
150-            else:
151-                content = ""
152-                action = None
153-        else:
154-            raise ValueError(f"Invalid action type: {type(action)}")
155-
156-        if action == "search":
157-            search_query = content
158-            logger.info(f"Search query: {search_query}")
159-            search_results = self._search(search_query)
160-            # search_results = ["pass"]
161-            observation = f"<information>{search_results.pop(0).strip()}</information>"
162-        elif action == "answer":
163-            # Check if the answer is correct
164-            format_score = compute_score_em_format(
165-                response,
166-                self.env[env_idx]["reward_model"]["ground_truth"],
167-            )
168-            # print(f"Format score: {score_format}")
169-            score = compute_score_em(
170-                solution_str=response,
171-                ground_truth=self.env[env_idx]["reward_model"]["ground_truth"],
172-                format_score=format_score,
173-            )
174-            # print(f"SubEM score: {score}")
175-            reward = score
176-            if score == 1:
177-                done = True
178-                observation = (
179-                    "Congratulations! You have answered the question correctly."
180-                )
181-            else:
182-                observation = "Sorry, your answer is incorrect. Please try again."
183-        else:
184-            observation = f"Your previous action is invalid. If you want to search, you should put the query between <search> and </search>. If you want to give the final answer, you should put the answer between <answer> and </answer>. Please try again."
185-        return observation, reward, done, None
186-
187-    def observation(self, env_idx):
188-        self._check_env_idx(env_idx)
189-        question = self.env[env_idx]["question"]
190-        user_prompt = f"""You must reason inside <think>...</think> first. If you do not have enough knowledge, issue a <search>...</search> and then STOP. Do not generate <information> or <answer> yet. Wait for external input wrapped in <information>...</information>. After receiving information, reason again in <think>. If confident, output your final answer in <answer>...</answer>. Do not output <answer> before receiving <information> unless you are fully confident. If you find no further external knowledge needed, you can directly provide the answer inside <answer> and </answer>, without detailed illustrations. For example, <answer> Beijing </answer>. Follow this process every time.\n\n Question: {question.strip()}"""
191-        return user_prompt
192-

$ git show d014732:agentenv-searchqa/agentenv_searchqa/env_wrapper.py | grep -n -A5 'def observation'
187:    def observation(self, env_idx):
188-        self._check_env_idx(env_idx)
189-        question = self.env[env_idx]["question"]
190-        user_prompt = f"""You must reason inside <think>...</think> first. If you do not have enough knowledge, issue a <search>...</search> and then STOP. Do not generate <information> or <answer> yet. Wait for external input wrapped in <information>...</information>. After receiving information, reason again in <think>. If confident, output your final answer in <answer>...</answer>. Do not output <answer> before receiving <information> unless you are fully confident. If you find no further external knowledge needed, you can directly provide the answer inside <answer> and </answer>, without detailed illustrations. For example, <answer> Beijing </answer>. Follow this process every time.\n\n Question: {question.strip()}"""
191-        return user_prompt
192-

$ git show d014732:agentenv-searchqa/agentenv_searchqa/env_wrapper.py | grep -n -A3 'def _search'
197:    def _search(self, search_query: str):
198-        results, scores = self.retriever.search(
199-            query=[search_query], num=3, return_score=True
200-        )

$ git show d014732:agentenv-searchqa/agentenv_searchqa/reward_score/__init__.py
from .qa_em import compute_score_em, compute_score_subem
from .qa_em_format import compute_score_em as compute_score_em_format
$ git show d014732:agentenv-searchqa/agentenv_searchqa/reward_score/qa_em.py | sed -n '/^def normalize_answer/,/^def subem_check/p'
def normalize_answer(s):
    def remove_articles(text):
        return re.sub(r"\b(a|an|the)\b", " ", text)

    def white_space_fix(text):
        return " ".join(text.split())

    def remove_punc(text):
        exclude = set(string.punctuation)
        return "".join(ch for ch in text if ch not in exclude)

    def lower(text):
        return text.lower()

    return white_space_fix(remove_articles(remove_punc(lower(s))))


def em_check(prediction, golden_answers):
    if isinstance(golden_answers, str):
        golden_answers = [golden_answers]
    normalized_prediction = normalize_answer(prediction)
    score = 0
    for golden_answer in golden_answers:
        golden_answer = normalize_answer(golden_answer)
        if golden_answer == normalized_prediction:
            score = 1
            break
    return score


def subem_check(prediction, golden_answers):

$ git show d014732:agentenv-searchqa/agentenv_searchqa/reward_score/qa_em.py | sed -n '/^def compute_score_em/,/^def compute_score_subem/p'
def compute_score_em(solution_str, ground_truth, method='strict', format_score=0., score=1.):
    """The scoring function for exact match (EM).

    Args:
        solution_str: the solution text
        ground_truth: the ground truth
        method: the method to extract the solution, choices are 'strict' and 'flexible'
        format_score: the score for the format
        score: the score for the correct answer
    """
    answer = extract_solution(solution_str=solution_str)
    # do_print = random.randint(1, 64) == 1
    
    # if do_print:
    #     print(f"--------------------------------")
    #     print(f"Golden answers: {ground_truth['target']}")
    #     print(f"Extracted answer: {answer}")
    #     print(f"Solution string: {solution_str}")
    
    if answer is None:
        return 0
    else:
        if em_check(answer, ground_truth['target']):
            return score
        else:
            return format_score


def compute_score_subem(solution_str, ground_truth, method='strict', format_score=0., score=1.):

$ git show d014732:agentenv-searchqa/agentenv_searchqa/reward_score/qa_em_format.py | sed -n '/^def compute_score_em/,$p'
def compute_score_em(solution_str, ground_truth, method='strict', structure_format_score=0, final_format_score=0, retrieval_score=0, format_score=0, score=1.):
    """The scoring function for exact match (EM).

    Args:
        solution_str: the solution text
        ground_truth: the ground truth
        method: the method to extract the solution, choices are 'strict' and 'flexible'
        format_score: the score for the format
        score: the score for the correct answer
    """
    is_valid_format, _ = is_valid_sequence(solution_str)
    retrieval_correct = False
    if is_valid_format:
        retrieval_correct = is_retrieval_correct(solution_str, ground_truth['target'])
    answer = extract_solution(solution_str=solution_str)
    do_print = random.randint(1, 64) == 1
    # do_print = True  # For debugging purposes, always print
    # if do_print:
    #     print(f"--------------------------------")
    #     print(f"Golden answers: {ground_truth['target']}")
    #     print(f"Extracted answer: {answer}")
    #     print(f"Solution string: {solution_str}")
            
    if answer is None:
        if is_valid_format:
            if retrieval_correct:
                return structure_format_score + retrieval_score # 0.3
            else:
                return structure_format_score # 0.2
        else:
            return 0
    else:
        if em_check(answer, ground_truth['target']):
            if is_valid_format:
                return score # 1
            else:
                return score - structure_format_score # 0.8
        elif is_valid_format:
            if retrieval_correct:
                return structure_format_score + retrieval_score # 0.3
            else:
                return structure_format_score # 0.2
        else:
            return final_format_score # 0.1

$ git show d014732:agentenv-sciworld/agentenv_sciworld/environment.py | sed -n '15,26p'
        init_env = ScienceWorldEnv()
        for key, value in init_env.tasks.items():
            if key not in exceptions:
                self.games += [
                    {"taskName": value, "variationIdx": i}
                    for i in range(init_env.getMaxVariations(value))
                ]
        init_env.close()
        del init_env

    def create(self):
        try:

$ git show d014732:agentenv-sciworld/agentenv_sciworld/environment.py | grep -n -A6 'def reset'
99:    def reset(self, idx: int, data_idx: int):
100-        try:
101-            self._check_id(idx, True)
102-            self.env[idx].load(
103-                self.games[data_idx]["taskName"], self.games[data_idx]["variationIdx"]
104-            )
105-

$ git show d014732:agentenv/agentenv/envs/babyai.py | grep -n -A5 'return StepOutput(' | tail -6
84:        return StepOutput(
85-            state=response["observation"],
86-            reward=response["score"],
87-            done=response["done"],
88-        )
89-

$ git show d014732:agentenv/agentenv/envs/sciworld.py | grep -n -A5 'return StepOutput(' | tail -6
854:        return StepOutput(
855-            state=response["observation"],
856-            reward=response["score"],
857-            done=response["done"],
858-        )
859-

$ git show d014732:agentenv/agentenv/envs/textcraft.py | grep -n -A5 'return StepOutput(' | tail -6
102:        return StepOutput(
103-            state=response["observation"],
104-            reward=response["reward"],
105-            done=response["done"],
106-        )
107-

$ git show d014732:agentenv/agentenv/envs/webarena.py | grep -n -A6 'reward = response'
82:        reward = response["reward"] if response["terminated"] else 0
83-        return StepOutput(
84-            state=response["observation"],
85-            reward=reward,
86-            done=response["terminated"],
87-            # action=action,
88-        )

$ git show d014732:agentenv-textcraft/agentenv_textcraft/env_wrapper.py | grep -n 'reward'
25:            payload = {"id": id, "observation": ob, "done": False, "reward": 0}
30:                "reward": 0,
40:            (ob, reward, done, _, _) = self.env[id].step(action)
41:            payload = {"observation": ob, "reward": reward, "done": done}
51:            payload = {"id": id, "observation": ob, "done": False, "reward": 0}
53:                {"observation": ob, "done": False, "reward": 0, "deleted": False}
