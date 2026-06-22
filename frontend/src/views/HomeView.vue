<template>
  <div v-if="homeContent" class="min-h-screen">
    <iframe
      v-if="isHomeContentUrl"
      :src="homeContent.trim()"
      class="h-screen w-full border-0"
      allowfullscreen
    ></iframe>
    <div v-else v-html="homeContent"></div>
  </div>

  <div v-else class="td-page">
    <header class="td-topbar">
      <nav class="td-shell td-nav" aria-label="TokenDeal">
        <a class="td-brand" href="#top" aria-label="TokenDeal 홈">
          <img class="td-brand-logo" src="/tokendeal-logo.png" alt="" />
          <span>TokenDeal</span>
        </a>
        <div class="td-nav-links" aria-label="주요 섹션">
          <a href="#solution">이용 방식</a>
          <a href="#models">지원 모델</a>
          <a href="#usecase">사용 사례</a>
          <a href="#faq">FAQ</a>
        </div>
        <div class="td-nav-actions">
          <a class="td-icon-button" href="#faq" aria-label="구매 전 필독">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" aria-hidden="true">
              <path d="M12 6v6l4 2" stroke-linecap="round" stroke-linejoin="round" />
              <path d="M21 12a9 9 0 1 1-3.4-7" stroke-linecap="round" />
            </svg>
          </a>
          <router-link class="td-cta" to="/login">1,000원으로 시작</router-link>
        </div>
      </nav>
    </header>

    <main id="top">
      <section class="td-hero" aria-labelledby="hero-title">
        <div class="td-shell td-hero-grid">
          <div class="td-hero-copy-wrap">
            <div class="td-eyebrow">
              <span class="td-eyebrow-dot" aria-hidden="true"></span>
              <span>AI coding credit for heavy users</span>
            </div>
            <h1 id="hero-title">
              <span>토큰 부족할 때,</span>
              <span>1,000원부터</span>
              <span>바로 충전</span>
            </h1>
            <p class="td-hero-copy">
              AI 코딩, 자동화, 장문 분석에 필요한 크레딧을 1,000원부터 충전하고
              필요한 만큼만 사용하세요.
            </p>
            <p class="td-hero-support">
              TokenDeal은 Codex 중심의 개발 작업부터 GPT, Claude, Gemini 기반 보조 작업까지
              하나의 크레딧 흐름으로 관리하는 충전식 AI 사용 서비스입니다.
            </p>
            <div class="td-hero-actions">
              <router-link class="td-cta td-cta-large" to="/login">1,000원으로 Codex 작업 바로 돌려보기</router-link>
            </div>
            <div class="td-friction">
              <span><span class="td-mini-check">✓</span>자동 결제 없음</span>
              <span><span class="td-mini-check">✓</span>사용량 기반 차감</span>
              <span><span class="td-mini-check">✓</span>코딩/자동화 작업 중심</span>
            </div>
          </div>

          <aside class="td-product-visual" aria-label="TokenDeal 실제 사용 대시보드">
            <div class="td-visual-top">
              <div class="td-window-dots" aria-hidden="true">
                <span></span>
                <span></span>
                <span></span>
              </div>
              <div class="td-visual-title">tokendeal://dashboard</div>
              <div class="td-status-pill">실제 화면 기반</div>
            </div>
            <div class="td-visual-body">
              <img
                class="td-dashboard-shot"
                src="/tokendeal-dashboard-real.png"
                alt="TokenDeal 실제 사용 대시보드 화면"
              />
            </div>
          </aside>
        </div>
      </section>

      <section class="td-section td-band" aria-labelledby="problem-title">
        <div class="td-shell">
          <div class="td-section-head">
            <div class="td-section-kicker">Problem</div>
            <h2 id="problem-title">AI 작업량이 늘수록, 구독만으로는 애매해집니다</h2>
            <p class="td-section-desc">
              매달 많이 쓰지 않는 사용자에게 고정 구독은 부담이고, 많이 쓰는 사용자에게는
              작업 중간의 토큰 부족이 흐름을 끊습니다.
            </p>
          </div>
          <div class="td-card-grid">
            <article class="td-info-card">
              <div class="td-card-icon" aria-hidden="true">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor">
                  <path d="M4 7h16M7 12h10M10 17h4" stroke-linecap="round" />
                </svg>
              </div>
              <h3>월 구독 전환이 부담스러운 사용자</h3>
              <p>필요한 날만 집중적으로 쓰는 경우라면, 매월 고정 결제보다 작은 금액 충전이 더 맞을 수 있습니다.</p>
            </article>
            <article class="td-info-card">
              <div class="td-card-icon" aria-hidden="true">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor">
                  <path d="M12 3v6l4 2" stroke-linecap="round" stroke-linejoin="round" />
                  <path d="M20 12a8 8 0 1 1-4.7-7.3" stroke-linecap="round" />
                </svg>
              </div>
              <h3>작업 중간에 토큰이 끊기는 상황</h3>
              <p>긴 코드 분석, 디버깅, 자동화 작업은 사용량이 큽니다. 중간에 멈추면 다시 흐름을 잡기 어렵습니다.</p>
            </article>
            <article class="td-info-card">
              <div class="td-card-icon" aria-hidden="true">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor">
                  <path d="M4 7h16v10H4z" stroke-linejoin="round" />
                  <path d="M8 11h4M8 15h8" stroke-linecap="round" />
                </svg>
              </div>
              <h3>필요한 날에만 결제하고 싶은 사용자</h3>
              <p>매일 쓰지 않는다면, 필요한 만큼만 충전하고 실제 사용량에 따라 차감되는 방식이 더 단순합니다.</p>
            </article>
          </div>
        </div>
      </section>

      <section id="solution" class="td-section" aria-labelledby="solution-title">
        <div class="td-shell td-solution-layout">
          <div class="td-section-head">
            <div class="td-section-kicker">Solution</div>
            <h2 id="solution-title">구독권을 사지 말고 크레딧을 충전하세요</h2>
            <p class="td-section-desc">
              TokenDeal은 Codex, 코딩 에이전트, 자동화 작업을 자주 쓰는 사용자를 위한
              충전식 AI 코딩 크레딧 서비스입니다.
            </p>
          </div>
          <div class="td-solution-flow" aria-label="TokenDeal 사용 흐름">
            <article class="td-solution-step">
              <div>
                <span class="td-step-number">01</span>
                <h3>필요한 만큼 충전</h3>
                <p>작은 금액으로 시작하고, 실제 사용량에 따라 크레딧이 차감됩니다.</p>
              </div>
              <span class="td-step-chip">1,000원부터</span>
            </article>
            <article class="td-solution-step">
              <div>
                <span class="td-step-number">02</span>
                <h3>AI 작업을 그대로 실행</h3>
                <p>코드 작성, 리팩토링, 디버깅, 문서 분석처럼 토큰 사용량이 큰 작업에 맞춥니다.</p>
              </div>
              <span class="td-step-chip">Codex 중심</span>
            </article>
            <article class="td-solution-step">
              <div>
                <span class="td-step-number">03</span>
                <h3>사용량만큼 차감</h3>
                <p>메인 흐름은 Codex 중심으로 두고, 분석·번역·요약 등은 지원 모델 범위 안에서 처리합니다.</p>
              </div>
              <span class="td-step-chip">자동 결제 없음</span>
            </article>
          </div>
        </div>
      </section>

      <section id="models" class="td-section td-model-section" aria-labelledby="models-title">
        <div class="td-shell">
          <div class="td-section-head">
            <div class="td-section-kicker">Available Models</div>
            <h2 id="models-title">작업 목적에 맞춰 모델을 선택하세요</h2>
            <p class="td-section-desc">
              Codex 작업을 중심으로 두고, 분석·요약·번역처럼 성격이 다른 작업은 지원 모델 범위 안에서 유연하게 처리합니다.
            </p>
          </div>
          <div class="td-model-grid">
            <article class="td-model-card">
              <div class="td-model-logo" aria-hidden="true">G</div>
              <div>
                <h3>GPT / Codex</h3>
                <p>코드 작성, 리팩토링, 디버깅처럼 개발 흐름이 긴 작업에 사용합니다.</p>
                <span class="td-model-badge">메인 작업</span>
              </div>
            </article>
            <article class="td-model-card">
              <div class="td-model-logo td-claude" aria-hidden="true">C</div>
              <div>
                <h3>Claude</h3>
                <p>긴 문서 분석, 구조화, 요약처럼 문맥을 오래 유지해야 하는 작업에 적합합니다.</p>
                <span class="td-model-badge">문서 분석</span>
              </div>
            </article>
            <article class="td-model-card">
              <div class="td-model-logo td-gemini" aria-hidden="true">◆</div>
              <div>
                <h3>Gemini</h3>
                <p>리서치, 번역, 요약 등 보조 작업을 목적에 맞게 처리합니다.</p>
                <span class="td-model-badge">보조 작업</span>
              </div>
            </article>
          </div>
        </div>
      </section>

      <section id="usecase" class="td-section td-band" aria-labelledby="usecase-title">
        <div class="td-shell td-usecase-wrap">
          <div>
            <div class="td-section-kicker">Use Case</div>
            <h2 id="usecase-title">이런 작업을 자주 한다면 충전형이 맞습니다</h2>
            <p class="td-usecase-emphasis">
              아래 작업을 자주 한다면, 필요한 만큼 충전하는 크레딧 방식이 더 효율적일 수 있습니다.
            </p>
          </div>
          <div class="td-checklist">
            <div class="td-check-item">
              <div class="td-check-icon">✓</div>
              <p>반복 업무를 AI로 자동화하며 스크립트, API 연동, 봇 작업을 자주 실행하는 사용자</p>
            </div>
            <div class="td-check-item">
              <div class="td-check-icon">✓</div>
              <p>UI 수정, 컴포넌트 생성, 버그 수정, 리팩토링에 Codex를 자주 쓰는 개발자와 프론트엔드 작업자</p>
            </div>
            <div class="td-check-item">
              <div class="td-check-icon">✓</div>
              <p>개발자는 아니지만 Codex로 MVP, 랜딩페이지, 자동화 도구를 빠르게 만들고 싶은 사용자</p>
            </div>
            <div class="td-check-item">
              <div class="td-check-icon">✓</div>
              <p>코드베이스, 에러 로그, 기획서, 리서치 문서를 AI에게 길게 분석시키는 사용자</p>
            </div>
          </div>
        </div>
      </section>

      <section class="td-section td-offer-section" aria-labelledby="offer-title">
        <div class="td-shell">
          <div class="td-offer-panel">
            <div class="td-badge">첫 충전 지정 혜택</div>
            <h2 id="offer-title" class="td-offer-title">
              1,000원 충전하면 <span>$30 크레딧</span>으로 시작합니다
            </h2>
            <p class="td-offer-desc">
              처음부터 큰 금액을 결제할 필요 없습니다. 작은 금액으로 충전하고,
              Codex·AI 코딩 작업에서 실제 차감 방식을 직접 확인해보세요.
            </p>
            <div class="td-offer-actions">
              <router-link class="td-cta td-cta-large" to="/login">1,000원으로 Codex 작업 바로 돌려보기</router-link>
            </div>
            <div class="td-friction td-friction-center">
              <span><span class="td-mini-check">✓</span>자동 결제 없음</span>
              <span><span class="td-mini-check">✓</span>회원가입 30초</span>
              <span><span class="td-mini-check">✓</span>필요할 때만 충전</span>
            </div>
            <p class="td-fine-print">
              크레딧 사용량은 모델, 입력/출력 길이, 캐시 사용 여부, 작업 방식에 따라 달라질 수 있습니다.
              첫 충전 혜택은 신규 사용자 1회에 한해 제공됩니다.
            </p>
          </div>
        </div>
      </section>

      <section id="faq" class="td-section" aria-labelledby="faq-title">
        <div class="td-shell">
          <div class="td-section-head">
            <div class="td-section-kicker">FAQ</div>
            <h2 id="faq-title">구매 전 확인해야 할 내용</h2>
          </div>
          <div class="td-faq-layout">
            <aside class="td-faq-note">
              <h3>구매 전 꼭 확인해주세요</h3>
              <ul>
                <li>TokenDeal은 OpenAI 공식 ChatGPT Plus/Pro 구독권 판매 서비스가 아닙니다.</li>
                <li>충전 금액은 TokenDeal 플랫폼 크레딧으로 적립되며, 실제 사용량에 따라 차감됩니다.</li>
                <li>AI 회사들은 구독별 제공 토큰량을 공개하지 않으므로 정확한 절감률은 보장할 수 없습니다.</li>
                <li>구매 후 크레딧을 사용하지 않은 경우에는 환불 가능하지만, 조금이라도 사용한 경우 환불이 불가능합니다.</li>
                <li>기존 ChatGPT/Codex 구독 계정의 연동 상품이 아니며, API 로그인 방식의 별도 계정으로 관리됩니다.</li>
              </ul>
            </aside>
            <div class="td-faq-list">
              <details open>
                <summary>Q. TokenDeal은 무엇인가요?</summary>
                <p>TokenDeal은 Codex와 AI 코딩 작업에 사용할 수 있는 플랫폼 크레딧 충전 서비스입니다. 충전한 금액은 TokenDeal 크레딧으로 적립되며, 사용량에 따라 차감됩니다.</p>
              </details>
              <details>
                <summary>Q. OpenAI 공식 ChatGPT Plus/Pro 구독권인가요?</summary>
                <p>아닙니다. TokenDeal은 OpenAI의 공식 ChatGPT Plus/Pro 구독권 판매 서비스가 아니며, 팀 초대 방식도 아닙니다. TokenDeal 플랫폼에서 제공하는 크레딧 기반 사용 서비스입니다.</p>
              </details>
              <details>
                <summary>Q. 기존 Codex와 100% 동일한가요?</summary>
                <p>Codex 사용 흐름을 기준으로 작업할 수 있도록 구성합니다. 다만 기존 ChatGPT/Codex 구독 계정과 연동되는 상품은 아니며, TokenDeal에서 제공하는 API 로그인 방식과 크레딧 기준으로 별도 관리됩니다.</p>
              </details>
              <details>
                <summary>Q. 기존 ChatGPT/Codex 계정과 연동되나요?</summary>
                <p>기존 ChatGPT 구독 계정의 연동 상품이 아닙니다. API 로그인 방식으로 사용하는 별도 계정이라고 생각하시면 됩니다.</p>
              </details>
              <details>
                <summary>Q. 환불은 어떻게 되나요?</summary>
                <p>구매 후 크레딧을 사용하지 않았을 경우에는 환불 가능합니다. 하지만 조금이라도 크레딧을 사용하신 경우 환불이 불가능합니다. 이 점을 꼭 유의해 주세요.</p>
              </details>
              <details>
                <summary>Q. 기존 모델보다 저렴한가요?</summary>
                <p>AI 회사들은 구독별 제공 토큰량을 공개하지 않습니다. 따라서 정확한 수치로 말할 수는 없지만, 사용 패턴에 따라 체감 비용을 낮출 수 있습니다. 모든 사용자에게 동일한 절감률을 보장하는 표현은 아닙니다.</p>
              </details>
            </div>
          </div>
        </div>
      </section>

      <section class="td-section td-final" aria-labelledby="final-title">
        <div class="td-shell">
          <div class="td-final-panel">
            <h2 id="final-title">비싼 AI 요금제, 이제 필요한 만큼만 쓰세요</h2>
            <p>
              1,000원만 충전해도 $30 크레딧으로 Codex·AI 코딩 작업의 실제 사용량 차감을 직접 확인할 수 있습니다.
            </p>
            <div class="td-offer-actions">
              <router-link class="td-cta td-cta-large" to="/login">1,000원으로 Codex 작업 바로 돌려보기</router-link>
            </div>
            <p class="td-fine-print">TokenDeal은 공식 ChatGPT Plus/Pro 구독권이 아닌 플랫폼 크레딧 기반 서비스입니다.</p>
          </div>
        </div>
      </section>
    </main>

    <footer class="td-footer">
      <div class="td-shell td-footer-row">
        <div>© {{ currentYear }} TokenDeal</div>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted } from 'vue'
import { useAuthStore, useAppStore } from '@/stores'

const authStore = useAuthStore()
const appStore = useAppStore()

const homeContent = computed(() => appStore.cachedPublicSettings?.home_content || '')
const isHomeContentUrl = computed(() => {
  const content = homeContent.value.trim()
  return content.startsWith('http://') || content.startsWith('https://')
})
const currentYear = computed(() => new Date().getFullYear())

onMounted(() => {
  authStore.checkAuth()

  if (!appStore.publicSettingsLoaded) {
    appStore.fetchPublicSettings()
  }
})
</script>

<style scoped>
.td-page {
  min-height: 100vh;
  overflow-x: hidden;
  background: linear-gradient(180deg, #fbfdff 0%, #fff 30rem);
  color: #16181d;
  font-family:
    "Noto Sans KR",
    system-ui,
    -apple-system,
    BlinkMacSystemFont,
    sans-serif;
  letter-spacing: 0;
}

.td-page * {
  box-sizing: border-box;
}

.td-page a {
  color: inherit;
  text-decoration: none;
}

.td-shell {
  width: min(1160px, calc(100% - 40px));
  margin: 0 auto;
}

.td-topbar {
  position: sticky;
  top: 0;
  z-index: 20;
  border-bottom: 1px solid rgba(223, 229, 238, 0.76);
  background: rgba(255, 255, 255, 0.78);
  backdrop-filter: blur(22px) saturate(1.15);
}

.td-nav {
  display: flex;
  min-height: 68px;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
}

.td-brand {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  color: #111827;
  font-weight: 800;
}

.td-brand-logo {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  object-fit: cover;
  box-shadow: 0 8px 18px rgba(17, 24, 39, 0.14);
}

.td-nav-links,
.td-nav-actions {
  display: flex;
  align-items: center;
  gap: 18px;
}

.td-nav-links {
  color: #5f6673;
  font-size: 14px;
  font-weight: 700;
}

.td-nav-actions {
  gap: 10px;
}

.td-icon-button {
  display: inline-grid;
  width: 40px;
  height: 40px;
  place-items: center;
  border: 1px solid #dfe5ee;
  border-radius: 50%;
  background: #fff;
  color: #5f6673;
}

.td-icon-button svg {
  width: 20px;
  height: 20px;
  stroke-width: 2;
}

.td-cta {
  display: inline-flex;
  min-height: 46px;
  align-items: center;
  justify-content: center;
  border: 1px solid #0b57d0;
  border-radius: 999px;
  background: #1a73e8;
  color: #fff;
  padding: 0 22px;
  box-shadow: 0 14px 34px rgba(26, 115, 232, 0.3);
  font-weight: 800;
  white-space: nowrap;
  transition:
    transform 160ms ease,
    box-shadow 160ms ease,
    background 160ms ease;
}

.td-cta:hover {
  background: #0b57d0;
  box-shadow: 0 18px 42px rgba(26, 115, 232, 0.34);
  transform: translateY(-1px);
}

.td-cta-large {
  min-height: 52px;
  padding: 0 26px;
  font-size: 16px;
}

.td-section {
  padding: 112px 0;
}

.td-band {
  border-top: 1px solid #dfe5ee;
  border-bottom: 1px solid #dfe5ee;
  background:
    linear-gradient(180deg, rgba(248, 250, 253, 0.86), rgba(248, 250, 253, 0.98)),
    #f8fafd;
}

.td-hero {
  position: relative;
  display: flex;
  min-height: calc(100vh - 68px);
  align-items: center;
  padding: 58px 0 72px;
  background:
    linear-gradient(#edf2f7 1px, transparent 1px),
    linear-gradient(90deg, #edf2f7 1px, transparent 1px),
    linear-gradient(135deg, rgba(232, 240, 254, 0.95) 0%, rgba(255, 255, 255, 0) 42%),
    linear-gradient(180deg, #fbfdff 0%, #ffffff 100%);
  background-size: 56px 56px;
}

.td-hero::before {
  position: absolute;
  inset: 0;
  background:
    linear-gradient(115deg, rgba(26, 115, 232, 0.1), transparent 34%),
    linear-gradient(280deg, rgba(52, 168, 83, 0.08), transparent 28%);
  content: "";
  pointer-events: none;
}

.td-hero::after {
  position: absolute;
  inset: auto 0 0;
  height: 34%;
  background: linear-gradient(to bottom, rgba(255, 255, 255, 0), #fff);
  content: "";
  pointer-events: none;
}

.td-hero-grid {
  position: relative;
  z-index: 1;
  display: grid;
  align-items: center;
  gap: 58px;
  grid-template-columns: minmax(0, 0.9fr) minmax(460px, 1fr);
}

.td-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 22px;
  border: 1px solid rgba(203, 213, 225, 0.86);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.86);
  box-shadow: 0 10px 30px rgba(30, 41, 59, 0.06);
  padding: 7px 12px;
  color: #5f6673;
  font-size: 13px;
  font-weight: 800;
}

.td-eyebrow-dot {
  width: 8px;
  height: 8px;
  margin-right: 28px;
  border-radius: 50%;
  background: #34a853;
  box-shadow: 14px 0 0 #fbbc04, 28px 0 0 #ea4335;
}

.td-page h1,
.td-page h2,
.td-page h3,
.td-page p {
  margin: 0;
}

.td-page h1 {
  max-width: 720px;
  color: #111827;
  font-size: clamp(42px, 5vw, 70px);
  font-weight: 800;
  letter-spacing: 0;
  line-height: 1.01;
  word-break: keep-all;
}

.td-page h1 span {
  display: block;
}

.td-hero-copy {
  max-width: 660px;
  margin-top: 26px;
  color: #3f4652;
  font-size: clamp(18px, 2.3vw, 23px);
  font-weight: 600;
  line-height: 1.58;
  word-break: keep-all;
}

.td-hero-support {
  max-width: 620px;
  margin-top: 16px;
  color: #5f6673;
  font-size: 15px;
  line-height: 1.75;
  word-break: keep-all;
}

.td-hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  margin-top: 30px;
}

.td-friction {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 18px;
  color: #5f6673;
  font-size: 13px;
  font-weight: 700;
}

.td-friction span {
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.td-friction-center {
  justify-content: center;
}

.td-mini-check {
  display: inline-grid;
  width: 18px;
  height: 18px;
  place-items: center;
  border-radius: 50%;
  background: #e8f5ee;
  color: #34a853;
  font-size: 12px;
}

.td-product-visual {
  position: relative;
  width: 100%;
  min-width: 0;
  overflow: hidden;
  border: 1px solid rgba(203, 213, 225, 0.88);
  border-radius: 8px;
  background: #fff;
  box-shadow: 0 30px 90px rgba(30, 41, 59, 0.16);
  transform: translateY(8px);
}

.td-product-visual::before {
  position: absolute;
  z-index: 1;
  inset: 0 0 auto;
  height: 3px;
  background: linear-gradient(90deg, #1a73e8, #34a853, #fbbc04, #ea4335);
  content: "";
}

.td-visual-top {
  display: flex;
  min-height: 54px;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  border-bottom: 1px solid #dfe5ee;
  background: rgba(251, 252, 255, 0.92);
  padding: 0 16px;
}

.td-window-dots {
  display: flex;
  gap: 7px;
}

.td-window-dots span {
  width: 10px;
  height: 10px;
  border-radius: 50%;
}

.td-window-dots span:nth-child(1) {
  background: #ea4335;
}

.td-window-dots span:nth-child(2) {
  background: #fbbc04;
}

.td-window-dots span:nth-child(3) {
  background: #34a853;
}

.td-visual-title {
  color: #5f6673;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 13px;
  font-weight: 500;
}

.td-status-pill {
  border: 1px solid #c8ead5;
  border-radius: 999px;
  background: #effaf3;
  color: #188038;
  padding: 5px 9px;
  font-size: 12px;
  font-weight: 800;
  white-space: nowrap;
}

.td-visual-body {
  background: linear-gradient(180deg, #fbfdff 0%, #f7fbfb 100%);
}

.td-dashboard-shot {
  display: block;
  width: 100%;
  aspect-ratio: 1784 / 1348;
  object-fit: cover;
  object-position: top center;
}

.td-section-head {
  max-width: 820px;
  margin-bottom: 42px;
}

.td-section-kicker {
  margin-bottom: 12px;
  color: #0b57d0;
  font-size: 13px;
  font-weight: 800;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.td-page h2 {
  color: #111827;
  font-size: clamp(32px, 4.4vw, 56px);
  font-weight: 800;
  line-height: 1.08;
  word-break: keep-all;
}

.td-section-desc {
  margin-top: 16px;
  color: #5f6673;
  font-size: 18px;
  line-height: 1.72;
  word-break: keep-all;
}

.td-card-grid,
.td-model-grid {
  display: grid;
  gap: 16px;
  grid-template-columns: repeat(3, minmax(0, 1fr));
}

.td-info-card,
.td-faq-note,
.td-faq-list details,
.td-offer-panel,
.td-final-panel {
  border: 1px solid rgba(223, 229, 238, 0.96);
  border-radius: 8px;
  background: #fff;
}

.td-info-card {
  position: relative;
  overflow: hidden;
  padding: 26px;
  box-shadow: 0 10px 30px rgba(30, 41, 59, 0.06);
}

.td-info-card:hover,
.td-check-item:hover,
.td-faq-list details:hover {
  border-color: #d3e3fd;
  box-shadow: 0 16px 44px rgba(30, 41, 59, 0.08);
}

.td-card-icon {
  display: grid;
  width: 42px;
  height: 42px;
  place-items: center;
  margin-bottom: 18px;
  border: 1px solid #d8e7ff;
  border-radius: 8px;
  background: #e8f0fe;
  color: #0b57d0;
}

.td-card-icon svg {
  width: 21px;
  height: 21px;
  stroke-width: 2;
}

.td-page h3 {
  color: #111827;
  font-size: 20px;
  font-weight: 800;
  line-height: 1.35;
  word-break: keep-all;
}

.td-info-card p {
  margin-top: 10px;
  color: #5f6673;
  font-size: 15px;
  line-height: 1.72;
  word-break: keep-all;
}

.td-solution-layout,
.td-usecase-wrap,
.td-faq-layout {
  display: grid;
  align-items: start;
  gap: 42px;
}

.td-solution-layout {
  grid-template-columns: minmax(0, 0.78fr) minmax(0, 1.22fr);
}

.td-solution-flow {
  position: relative;
  display: grid;
  overflow: hidden;
  border: 1px solid rgba(203, 213, 225, 0.92);
  border-radius: 8px;
  background: #fff;
  box-shadow: 0 30px 90px rgba(30, 41, 59, 0.16);
  grid-template-columns: repeat(3, minmax(0, 1fr));
}

.td-solution-flow::before {
  position: absolute;
  inset: 0 0 auto;
  height: 6px;
  background: linear-gradient(90deg, #1a73e8, #34a853, #fbbc04);
  content: "";
}

.td-solution-step {
  position: relative;
  display: grid;
  min-height: 330px;
  align-content: space-between;
  gap: 28px;
  border-right: 1px solid #dfe5ee;
  padding: 34px 28px 28px;
}

.td-solution-step:last-child {
  border-right: 0;
}

.td-step-number {
  display: inline-flex;
  width: 42px;
  height: 42px;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  background: #111827;
  color: #fff;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 14px;
  font-weight: 800;
}

.td-solution-step h3 {
  margin-top: 22px;
}

.td-solution-step p {
  margin-top: 10px;
  color: #5f6673;
  font-size: 15px;
  line-height: 1.72;
  word-break: keep-all;
}

.td-step-chip {
  display: inline-flex;
  width: fit-content;
  min-height: 32px;
  align-items: center;
  border: 1px solid #d8e7ff;
  border-radius: 999px;
  background: #f5f9ff;
  color: #0b57d0;
  padding: 0 11px;
  font-size: 12px;
  font-weight: 900;
}

.td-model-section,
.td-offer-section {
  background:
    linear-gradient(#e9eef6 1px, transparent 1px),
    linear-gradient(90deg, #e9eef6 1px, transparent 1px),
    #fbfdff;
  background-size: 48px 48px;
}

.td-model-card {
  display: flex;
  min-height: 134px;
  align-items: center;
  gap: 18px;
  border: 1px solid rgba(223, 229, 238, 0.96);
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.92);
  padding: 24px;
  box-shadow: 0 10px 30px rgba(30, 41, 59, 0.06);
}

.td-model-logo {
  display: grid;
  flex: 0 0 auto;
  width: 54px;
  height: 54px;
  place-items: center;
  border: 1px solid #dfe5ee;
  border-radius: 50%;
  background: #fff;
  color: #111827;
  font-size: 20px;
  font-weight: 900;
}

.td-claude {
  color: #d97757;
}

.td-gemini {
  color: #3186ff;
}

.td-model-card p {
  margin-top: 6px;
  color: #5f6673;
  font-size: 14px;
  line-height: 1.58;
  word-break: keep-all;
}

.td-model-badge {
  display: inline-flex;
  margin-top: 10px;
  border-radius: 999px;
  background: #e8f5ee;
  color: #34a853;
  padding: 4px 9px;
  font-size: 12px;
  font-weight: 900;
}

.td-usecase-wrap {
  grid-template-columns: minmax(0, 0.82fr) minmax(0, 1.18fr);
}

.td-checklist {
  display: grid;
  gap: 14px;
}

.td-check-item {
  display: grid;
  align-items: start;
  gap: 14px;
  grid-template-columns: 34px minmax(0, 1fr);
  border: 1px solid rgba(223, 229, 238, 0.96);
  border-radius: 8px;
  background: #fff;
  padding: 19px 20px;
  box-shadow: 0 10px 30px rgba(30, 41, 59, 0.06);
}

.td-check-icon {
  display: grid;
  width: 34px;
  height: 34px;
  place-items: center;
  border-radius: 50%;
  background: #e8f5ee;
  color: #34a853;
  font-weight: 900;
}

.td-check-item p {
  color: #3f4652;
  font-size: 15px;
  font-weight: 600;
  line-height: 1.65;
}

.td-usecase-emphasis {
  margin-top: 24px;
  border: 1px solid #d8e7ff;
  border-radius: 8px;
  background: #fff;
  padding: 18px 20px;
  color: #111827;
  font-size: 19px;
  font-weight: 800;
  line-height: 1.55;
  word-break: keep-all;
  box-shadow: 0 10px 30px rgba(30, 41, 59, 0.06);
}

.td-offer-section {
  background-color: #f7f9fd;
}

.td-offer-panel,
.td-final-panel {
  max-width: 920px;
  margin: 0 auto;
  overflow: hidden;
  padding: clamp(34px, 5vw, 66px);
  box-shadow: 0 30px 90px rgba(30, 41, 59, 0.16);
  text-align: center;
}

.td-badge {
  display: inline-flex;
  margin-bottom: 18px;
  border: 1px solid #c8ead5;
  border-radius: 999px;
  background: #effaf3;
  color: #188038;
  padding: 7px 12px;
  font-size: 13px;
  font-weight: 900;
}

.td-offer-title span {
  color: #0b57d0;
}

.td-offer-desc,
.td-final-panel p {
  max-width: 680px;
  margin: 18px auto 0;
  color: #5f6673;
  font-size: 17px;
  line-height: 1.72;
  word-break: keep-all;
}

.td-offer-actions {
  display: flex;
  justify-content: center;
  margin-top: 28px;
}

.td-fine-print {
  max-width: 720px;
  margin: 22px auto 0;
  color: #87909f;
  font-size: 12px;
  line-height: 1.7;
}

.td-faq-layout {
  grid-template-columns: minmax(280px, 0.8fr) minmax(0, 1.2fr);
}

.td-faq-note {
  padding: 26px;
}

.td-faq-note ul {
  display: grid;
  gap: 12px;
  margin: 16px 0 0;
  padding-left: 18px;
  color: #5f6673;
  font-size: 14px;
  line-height: 1.66;
}

.td-faq-list {
  display: grid;
  gap: 12px;
}

.td-faq-list details {
  padding: 20px 22px;
}

.td-faq-list summary {
  cursor: pointer;
  color: #111827;
  font-size: 16px;
  font-weight: 800;
}

.td-faq-list details p {
  margin-top: 12px;
  color: #5f6673;
  font-size: 14px;
  line-height: 1.7;
  word-break: keep-all;
}

.td-final {
  background: #fff;
}

.td-footer {
  border-top: 1px solid #dfe5ee;
  background: #fff;
  padding: 28px 0;
}

.td-footer-row {
  color: #87909f;
  font-size: 13px;
  font-weight: 700;
}

@media (max-width: 980px) {
  .td-nav-links {
    display: none;
  }

  .td-hero-grid,
  .td-solution-layout,
  .td-usecase-wrap,
  .td-faq-layout {
    grid-template-columns: 1fr;
  }

  .td-hero {
    min-height: auto;
    padding-top: 74px;
  }

  .td-card-grid,
  .td-model-grid,
  .td-solution-flow {
    grid-template-columns: 1fr;
  }

  .td-solution-step {
    min-height: auto;
    border-right: 0;
    border-bottom: 1px solid #dfe5ee;
  }

  .td-solution-step:last-child {
    border-bottom: 0;
  }
}

@media (max-width: 640px) {
  .td-shell {
    width: min(100% - 28px, 1160px);
  }

  .td-nav {
    min-height: 62px;
  }

  .td-icon-button {
    display: none;
  }

  .td-brand span {
    font-size: 15px;
  }

  .td-cta {
    min-height: 42px;
    padding: 0 16px;
    font-size: 13px;
  }

  .td-cta-large {
    width: 100%;
    min-height: 50px;
  }

  .td-section {
    padding: 76px 0;
  }

  .td-page h1 {
    font-size: 42px;
  }

  .td-hero-copy {
    font-size: 18px;
  }

  .td-visual-title,
  .td-status-pill {
    font-size: 11px;
  }

  .td-offer-panel,
  .td-final-panel,
  .td-faq-note,
  .td-info-card {
    padding: 22px;
  }
}
</style>
