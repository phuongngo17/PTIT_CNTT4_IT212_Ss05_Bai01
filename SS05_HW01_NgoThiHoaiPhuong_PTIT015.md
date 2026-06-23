# Đáp án lựa chọn: **Phương án B**

## 1. Phân tích lý do lựa chọn phương án B

Phương án B là prompt tối ưu nhất vì nó áp dụng đầy đủ nguyên tắc của **Prompt Engineering**, đặc biệt là kỹ thuật **Chain-of-thought (CoT)** và cấu trúc 5 thành phần của một prompt tốt:

### Cấu trúc 5 thành phần của Prompt


| Thành phần                                 | Thể hiện trong phương án B                                                    | Ý nghĩa                                                                              |
| -------------------------------------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **1. Role (Vai trò)**                       | "Đóng vai trò là Java Developer chuyên nghiệp kiêm chuyên gia tài chính" | Giúp AI có góc nhìn kép: vừa hiểu lập trình Java vừa hiểu nghiệp vụ thuế |
| **2. Task (Nhiệm vụ)**                     | "Viết class Java tính thuế TNCN lũy tiến dựa trên thu nhập chịu thuế"    | Xác định rõ mục tiêu cần tạo ra                                                |
| **3. Context (Bối cảnh)**                  | Có giảm trừ bản thân, người phụ thuộc, bảo hiểm, các bậc thuế        | Cung cấp đầy đủ dữ liệu nghiệp vụ để tránh AI tự đoán                   |
| **4. Constraints (Ràng buộc)**             | Java 17, BigDecimal, không sai số tiền tệ                                      | Giúp AI tạo code phù hợp hệ thống thực tế                                      |
| **5. Output Format (Định dạng đầu ra)** | Phân tích → công thức → dry-run → code                                      | Ép AI kiểm tra logic trước khi sinh code                                           |



# 2. Lý do loại bỏ các phương án còn lại

## Phương án A

Prompt:

> "Hãy viết hàm Java tính thuế thu nhập cá nhân lũy tiến theo biểu thuế Việt Nam hiện hành. Hãy tối ưu nhất."

### Nhược điểm:

### 1. Thiếu Context

Không nói rõ:

* giảm trừ bản thân bao nhiêu
* người phụ thuộc bao nhiêu
* bảo hiểm tính thế nào
* các bậc thuế

AI có thể tự lấy dữ liệu khác nhau.

Ví dụ:

AI có thể lấy biểu thuế cũ hoặc mới.

---

### 2. Không có ràng buộc kỹ thuật

Không yêu cầu:

* Java version
* kiểu dữ liệu

AI có thể sinh:

<pre class="overflow-visible! px-0!" data-start="2867" data-end="2890"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼ11">double</span><span> </span><span class="ͼ11">tax</span><span>;</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>

Dẫn đến lỗi:

<pre class="overflow-visible! px-0!" data-start="2906" data-end="2930"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>0.1 + 0.2 != 0.3</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>

trong tính toán tiền.

---

### 3. Không yêu cầu kiểm tra logic

Không có:

* phân tích
* công thức
* test case

AI có thể sinh code chạy được nhưng sai nghiệp vụ.

---

## Phương án C

Prompt:

> "Sử dụng Java Stream API song song để tính toán cực nhanh các bậc thuế"

### Nhược điểm:

### 1. Tập trung sai vấn đề

Tính thuế TNCN là bài toán:

* ít dữ liệu
* chỉ có 7 bậc thuế

Không cần tối ưu song song.

Dùng:

<pre class="overflow-visible! px-0!" data-start="3347" data-end="3375"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼ11">parallelStream</span><span>()</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>

có thể làm:

* tăng overhead
* code khó đọc
* khó debug

---

### 2. Không đảm bảo độ chính xác tài chính

Không yêu cầu:

<pre class="overflow-visible! px-0!" data-start="3500" data-end="3518"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>BigDecimal</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>

AI có thể dùng:

<pre class="overflow-visible! px-0!" data-start="3537" data-end="3555"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼ11">double</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>

gây sai số.

---

### 3. Không có quy trình suy luận

Không yêu cầu:

* phân tích nghiệp vụ
* dry-run
* kiểm tra ranh giới

Nguy cơ sai logic cao.


# 3. Mã nguồn Java sinh ra từ prompt tối ưu (Phương án B)

<pre class="overflow-visible! px-0!" data-start="3769" data-end="7054"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼv">import</span><span> </span><span class="ͼ11">java</span><span class="ͼv">.</span><span class="ͼ11">math</span><span class="ͼv">.</span><span class="ͼ11">BigDecimal</span><span>;</span><br/><span class="ͼv">import</span><span> </span><span class="ͼ11">java</span><span class="ͼv">.</span><span class="ͼ11">math</span><span class="ͼv">.</span><span class="ͼ11">RoundingMode</span><span>;</span><br/><br/><span class="ͼv">public</span><span> </span><span class="ͼv">class</span><span> </span><span class="ͼ11">PersonalIncomeTaxCalculator</span><span> {</span><br/><br/><span>    </span><span class="ͼv">private</span><span> </span><span class="ͼv">static</span><span> </span><span class="ͼv">final</span><span> </span><span class="ͼ11">BigDecimal</span><span> </span><span class="ͼ11">SELF_DEDUCTION</span><span> </span><span class="ͼv">=</span><br/><span>            </span><span class="ͼv">new</span><span> </span><span class="ͼ11">BigDecimal</span><span>(</span><span class="ͼz">"11000000"</span><span>);</span><br/><br/><span>    </span><span class="ͼv">private</span><span> </span><span class="ͼv">static</span><span> </span><span class="ͼv">final</span><span> </span><span class="ͼ11">BigDecimal</span><span> </span><span class="ͼ11">DEPENDENT_DEDUCTION</span><span> </span><span class="ͼv">=</span><br/><span>            </span><span class="ͼv">new</span><span> </span><span class="ͼ11">BigDecimal</span><span>(</span><span class="ͼz">"4400000"</span><span>);</span><br/><br/><span>    </span><span class="ͼv">private</span><span> </span><span class="ͼv">static</span><span> </span><span class="ͼv">final</span><span> </span><span class="ͼ11">BigDecimal</span><span> </span><span class="ͼ11">INSURANCE_RATE</span><span> </span><span class="ͼv">=</span><br/><span>            </span><span class="ͼv">new</span><span> </span><span class="ͼ11">BigDecimal</span><span>(</span><span class="ͼz">"0.105"</span><span>);</span><br/><br/><br/><span>    </span><span class="ͼv">public</span><span> </span><span class="ͼv">static</span><span> </span><span class="ͼ11">BigDecimal</span><span> </span><span class="ͼ11">calculateTax</span><span>(</span><br/><span>            </span><span class="ͼ11">BigDecimal</span><span> </span><span class="ͼ11">totalIncome</span><span>,</span><br/><span>            </span><span class="ͼ11">int</span><span> </span><span class="ͼ11">dependents</span><span>,</span><br/><span>            </span><span class="ͼ11">boolean</span><span> </span><span class="ͼ11">hasInsurance</span><br/><span>    ) {</span><br/><br/><span>        </span><span class="ͼt">// Tính bảo hiểm</span><br/><span>        </span><span class="ͼ11">BigDecimal</span><span> </span><span class="ͼ11">insurance</span><span> </span><span class="ͼv">=</span><span> </span><span class="ͼ11">BigDecimal</span><span class="ͼv">.</span><span class="ͼ11">ZERO</span><span>;</span><br/><br/><span>        </span><span class="ͼv">if</span><span> (</span><span class="ͼ11">hasInsurance</span><span>) {</span><br/><span>            </span><span class="ͼ11">insurance</span><span> </span><span class="ͼv">=</span><br/><span>                    </span><span class="ͼ11">totalIncome</span><span class="ͼv">.</span><span class="ͼ11">multiply</span><span>(</span><span class="ͼ11">INSURANCE_RATE</span><span>);</span><br/><span>        }</span><br/><br/><br/><span>        </span><span class="ͼt">// Giảm trừ gia cảnh</span><br/><span>        </span><span class="ͼ11">BigDecimal</span><span> </span><span class="ͼ11">deduction</span><span> </span><span class="ͼv">=</span><br/><span>                </span><span class="ͼ11">SELF_DEDUCTION</span><span class="ͼv">.</span><span class="ͼ11">add</span><span>(</span><br/><span>                        </span><span class="ͼ11">DEPENDENT_DEDUCTION</span><span class="ͼv">.</span><span class="ͼ11">multiply</span><span>(</span><br/><span>                                </span><span class="ͼ11">BigDecimal</span><span class="ͼv">.</span><span class="ͼ11">valueOf</span><span>(</span><span class="ͼ11">dependents</span><span>)</span><br/><span>                        )</span><br/><span>                );</span><br/><br/><br/><span>        </span><span class="ͼt">// Thu nhập tính thuế</span><br/><span>        </span><span class="ͼ11">BigDecimal</span><span> </span><span class="ͼ11">taxableIncome</span><span> </span><span class="ͼv">=</span><br/><span>                </span><span class="ͼ11">totalIncome</span><br/><span>                        </span><span class="ͼv">.</span><span class="ͼ11">subtract</span><span>(</span><span class="ͼ11">insurance</span><span>)</span><br/><span>                        </span><span class="ͼv">.</span><span class="ͼ11">subtract</span><span>(</span><span class="ͼ11">deduction</span><span>);</span><br/><br/><br/><span>        </span><span class="ͼv">if</span><span> (</span><span class="ͼ11">taxableIncome</span><span class="ͼv">.</span><span class="ͼ11">compareTo</span><span>(</span><span class="ͼ11">BigDecimal</span><span class="ͼv">.</span><span class="ͼ11">ZERO</span><span>) </span><span class="ͼv"><=</span><span> </span><span class="ͼy">0</span><span>) {</span><br/><span>            </span><span class="ͼv">return</span><span> </span><span class="ͼ11">BigDecimal</span><span class="ͼv">.</span><span class="ͼ11">ZERO</span><span>;</span><br/><span>        }</span><br/><br/><br/><span>        </span><span class="ͼv">return</span><span> </span><span class="ͼ11">calculateProgressiveTax</span><span>(</span><span class="ͼ11">taxableIncome</span><span>)</span><br/><span>                </span><span class="ͼv">.</span><span class="ͼ11">setScale</span><span>(</span><span class="ͼy">0</span><span>, </span><span class="ͼ11">RoundingMode</span><span class="ͼv">.</span><span class="ͼ11">HALF_UP</span><span>);</span><br/><span>    }</span><br/><br/><br/><br/><span>    </span><span class="ͼv">private</span><span> </span><span class="ͼv">static</span><span> </span><span class="ͼ11">BigDecimal</span><span> </span><span class="ͼ11">calculateProgressiveTax</span><span>(</span><br/><span>            </span><span class="ͼ11">BigDecimal</span><span> </span><span class="ͼ11">income</span><br/><span>    ) {</span><br/><br/><span>        </span><span class="ͼ11">BigDecimal</span><span> </span><span class="ͼ11">tax</span><span> </span><span class="ͼv">=</span><span> </span><span class="ͼ11">BigDecimal</span><span class="ͼv">.</span><span class="ͼ11">ZERO</span><span>;</span><br/><br/><br/><span>        </span><span class="ͼ11">BigDecimal</span><span>[] </span><span class="ͼ11">limits</span><span> </span><span class="ͼv">=</span><span> {</span><br/><br/><span>                </span><span class="ͼv">new</span><span> </span><span class="ͼ11">BigDecimal</span><span>(</span><span class="ͼz">"5000000"</span><span>),</span><br/><span>                </span><span class="ͼv">new</span><span> </span><span class="ͼ11">BigDecimal</span><span>(</span><span class="ͼz">"5000000"</span><span>),</span><br/><span>                </span><span class="ͼv">new</span><span> </span><span class="ͼ11">BigDecimal</span><span>(</span><span class="ͼz">"8000000"</span><span>),</span><br/><span>                </span><span class="ͼv">new</span><span> </span><span class="ͼ11">BigDecimal</span><span>(</span><span class="ͼz">"14000000"</span><span>),</span><br/><span>                </span><span class="ͼv">new</span><span> </span><span class="ͼ11">BigDecimal</span><span>(</span><span class="ͼz">"20000000"</span><span>),</span><br/><span>                </span><span class="ͼv">new</span><span> </span><span class="ͼ11">BigDecimal</span><span>(</span><span class="ͼz">"28000000"</span><span>)</span><br/><br/><span>        };</span><br/><br/><br/><span>        </span><span class="ͼ11">BigDecimal</span><span>[] </span><span class="ͼ11">rates</span><span> </span><span class="ͼv">=</span><span> {</span><br/><br/><span>                </span><span class="ͼv">new</span><span> </span><span class="ͼ11">BigDecimal</span><span>(</span><span class="ͼz">"0.05"</span><span>),</span><br/><span>                </span><span class="ͼv">new</span><span> </span><span class="ͼ11">BigDecimal</span><span>(</span><span class="ͼz">"0.10"</span><span>),</span><br/><span>                </span><span class="ͼv">new</span><span> </span><span class="ͼ11">BigDecimal</span><span>(</span><span class="ͼz">"0.15"</span><span>),</span><br/><span>                </span><span class="ͼv">new</span><span> </span><span class="ͼ11">BigDecimal</span><span>(</span><span class="ͼz">"0.20"</span><span>),</span><br/><span>                </span><span class="ͼv">new</span><span> </span><span class="ͼ11">BigDecimal</span><span>(</span><span class="ͼz">"0.25"</span><span>),</span><br/><span>                </span><span class="ͼv">new</span><span> </span><span class="ͼ11">BigDecimal</span><span>(</span><span class="ͼz">"0.30"</span><span>),</span><br/><span>                </span><span class="ͼv">new</span><span> </span><span class="ͼ11">BigDecimal</span><span>(</span><span class="ͼz">"0.35"</span><span>)</span><br/><br/><span>        };</span><br/><br/><br/><span>        </span><span class="ͼ11">BigDecimal</span><span> </span><span class="ͼ11">remaining</span><span> </span><span class="ͼv">=</span><span> </span><span class="ͼ11">income</span><span>;</span><br/><br/><br/><span>        </span><span class="ͼv">for</span><span> (</span><span class="ͼ11">int</span><span> </span><span class="ͼ11">i</span><span> </span><span class="ͼv">=</span><span> </span><span class="ͼy">0</span><span>; </span><span class="ͼ11">i</span><span> </span><span class="ͼv"><</span><span> </span><span class="ͼ11">limits</span><span class="ͼv">.</span><span class="ͼ11">length</span><span>; </span><span class="ͼ11">i</span><span class="ͼv">++</span><span>) {</span><br/><br/><span>            </span><span class="ͼv">if</span><span> (</span><span class="ͼ11">remaining</span><span class="ͼv">.</span><span class="ͼ11">compareTo</span><span>(</span><span class="ͼ11">BigDecimal</span><span class="ͼv">.</span><span class="ͼ11">ZERO</span><span>) </span><span class="ͼv"><=</span><span> </span><span class="ͼy">0</span><span>) {</span><br/><span>                </span><span class="ͼv">break</span><span>;</span><br/><span>            }</span><br/><br/><br/><span>            </span><span class="ͼ11">BigDecimal</span><span> </span><span class="ͼ11">taxablePart</span><span> </span><span class="ͼv">=</span><br/><span>                    </span><span class="ͼ11">remaining</span><span class="ͼv">.</span><span class="ͼ11">min</span><span>(</span><span class="ͼ11">limits</span><span>[</span><span class="ͼ11">i</span><span>]);</span><br/><br/><br/><span>            </span><span class="ͼ11">tax</span><span> </span><span class="ͼv">=</span><span> </span><span class="ͼ11">tax</span><span class="ͼv">.</span><span class="ͼ11">add</span><span>(</span><br/><span>                    </span><span class="ͼ11">taxablePart</span><span class="ͼv">.</span><span class="ͼ11">multiply</span><span>(</span><span class="ͼ11">rates</span><span>[</span><span class="ͼ11">i</span><span>])</span><br/><span>            );</span><br/><br/><br/><span>            </span><span class="ͼ11">remaining</span><span> </span><span class="ͼv">=</span><br/><span>                    </span><span class="ͼ11">remaining</span><span class="ͼv">.</span><span class="ͼ11">subtract</span><span>(</span><span class="ͼ11">taxablePart</span><span>);</span><br/><span>        }</span><br/><br/><br/><span>        </span><span class="ͼt">// Bậc cuối trên 80 triệu</span><br/><span>        </span><span class="ͼv">if</span><span> (</span><span class="ͼ11">remaining</span><span class="ͼv">.</span><span class="ͼ11">compareTo</span><span>(</span><span class="ͼ11">BigDecimal</span><span class="ͼv">.</span><span class="ͼ11">ZERO</span><span>) </span><span class="ͼv">></span><span> </span><span class="ͼy">0</span><span>) {</span><br/><br/><span>            </span><span class="ͼ11">tax</span><span> </span><span class="ͼv">=</span><span> </span><span class="ͼ11">tax</span><span class="ͼv">.</span><span class="ͼ11">add</span><span>(</span><br/><span>                    </span><span class="ͼ11">remaining</span><span class="ͼv">.</span><span class="ͼ11">multiply</span><span>(</span><span class="ͼ11">rates</span><span>[</span><span class="ͼy">6</span><span>])</span><br/><span>            );</span><br/><br/><span>        }</span><br/><br/><br/><span>        </span><span class="ͼv">return</span><span> </span><span class="ͼ11">tax</span><span>;</span><br/><span>    }</span><br/><br/><br/><br/><span>    </span><span class="ͼv">public</span><span> </span><span class="ͼv">static</span><span> </span><span class="ͼv">void</span><span> </span><span class="ͼ11">main</span><span>(</span><span class="ͼ11">String</span><span>[] </span><span class="ͼ11">args</span><span>) {</span><br/><br/><br/><span>        </span><span class="ͼ11">BigDecimal</span><span> </span><span class="ͼ11">income</span><span> </span><span class="ͼv">=</span><br/><span>                </span><span class="ͼv">new</span><span> </span><span class="ͼ11">BigDecimal</span><span>(</span><span class="ͼz">"30000000"</span><span>);</span><br/><br/><br/><span>        </span><span class="ͼ11">BigDecimal</span><span> </span><span class="ͼ11">tax</span><span> </span><span class="ͼv">=</span><br/><span>                </span><span class="ͼ11">calculateTax</span><span>(</span><br/><span>                        </span><span class="ͼ11">income</span><span>,</span><br/><span>                        </span><span class="ͼy">1</span><span>,</span><br/><span>                        </span><span class="ͼy">false</span><br/><span>                );</span><br/><br/><br/><span>        </span><span class="ͼ11">System</span><span class="ͼv">.</span><span class="ͼ11">out</span><span class="ͼv">.</span><span class="ͼ11">println</span><span>(</span><br/><span>                </span><span class="ͼz">"Thuế phải nộp: "</span><br/><span>                </span><span class="ͼv">+</span><span> </span><span class="ͼ11">tax</span><br/><span>                </span><span class="ͼv">+</span><span> </span><span class="ͼz">" VND"</span><br/><span>        );</span><br/><br/><span>    }</span><br/><span>}</span></code></pre></div></div></div></div></div></div></div></div></div></div></div></div></div></div></pre>
