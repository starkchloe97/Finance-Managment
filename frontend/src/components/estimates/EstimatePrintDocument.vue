<script setup>
import { computed } from 'vue'
import { money } from '@/utils/money'

const props = defineProps({
  estimate: { type: Object, required: true },
  specifications: { type: Array, default: () => [] },
})

const customer = computed(() => props.estimate.customer || {})
const subtotal = computed(() => Number(props.estimate.estimated_sell) || 0)
const tax = computed(() => Number(props.estimate.tax_amount) || 0)
const total = computed(() => Number(props.estimate.grand_total) || subtotal.value + tax.value)
const when = (value) => (value ? String(value).slice(0, 10) : '—')
const serviceLabel = computed(
  () =>
    ({
      rental: 'Transportation / rent-a-car',
      transportation: 'Transportation job',
      repair: 'Vehicle repair & maintenance',
    })[props.estimate.estimate_type] || 'Transportation job',
)
</script>

<template>
  <article class="estimate-print-document">
    <header class="document-header">
      <div>
        <h1>Estimate / Quotation</h1>
        <p>{{ serviceLabel }}</p>
      </div>
      <dl class="document-number">
        <div>
          <dt>Estimate no.</dt>
          <dd>{{ estimate.code }}</dd>
        </div>
        <div>
          <dt>Issued</dt>
          <dd>{{ when(estimate.estimate_date) }}</dd>
        </div>
        <div>
          <dt>Valid until</dt>
          <dd>{{ when(estimate.valid_until) }}</dd>
        </div>
      </dl>
    </header>

    <section class="customer-block">
      <h2>Prepared for</h2>
      <strong>{{ customer.company || customer.name || 'Customer' }}</strong>
      <p v-if="customer.company && customer.name">{{ customer.name }}</p>
      <p v-if="customer.address">{{ customer.address }}</p>
      <p v-if="customer.phone">{{ customer.phone }}</p>
      <p v-if="customer.email">{{ customer.email }}</p>
      <p v-if="estimate.pickup || estimate.destination">
        <span v-if="estimate.pickup">{{ estimate.pickup }}</span>
        <span v-if="estimate.pickup && estimate.destination"> → </span>
        <span v-if="estimate.destination">{{ estimate.destination }}</span>
      </p>
    </section>

    <section v-if="specifications.length" class="specification-block">
      <h2>Service details</h2>
      <dl>
        <div v-for="item in specifications" :key="item.label">
          <dt>{{ item.label }}</dt>
          <dd>{{ item.value }}</dd>
        </div>
      </dl>
    </section>

    <table class="quote-table">
      <thead>
        <tr>
          <th>Description</th>
          <th>Category</th>
          <th class="numeric">Qty</th>
          <th class="numeric">Rate (PKR)</th>
          <th class="numeric">Amount (PKR)</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="item in estimate.items || []" :key="item.id || item.title">
          <td>
            <strong>{{ item.title }}</strong>
            <span v-if="item.remarks" class="item-remarks">{{ item.remarks }}</span>
          </td>
          <td>{{ item.category || '—' }}</td>
          <td class="numeric">{{ Number(item.quantity) }}</td>
          <td class="numeric">{{ money(item.sell_price) }}</td>
          <td class="numeric">
            {{ money(item.sell_total ?? Number(item.quantity) * Number(item.sell_price)) }}
          </td>
        </tr>
      </tbody>
    </table>

    <section class="totals-block" aria-label="Quote totals">
      <div>
        <span>Subtotal</span>
        <strong>PKR {{ money(subtotal) }}</strong>
      </div>
      <div>
        <span>GST / tax ({{ Number(estimate.tax_rate || 0).toFixed(2) }}%)</span>
        <strong>PKR {{ money(tax) }}</strong>
      </div>
      <div class="grand-total">
        <span>Total quoted</span>
        <strong>PKR {{ money(total) }}</strong>
      </div>
    </section>

    <section
      v-if="estimate.payment_terms || estimate.terms || estimate.remarks"
      class="terms-block"
    >
      <div v-if="estimate.payment_terms">
        <h2>Payment terms</h2>
        <p>{{ estimate.payment_terms }}</p>
      </div>
      <div v-if="estimate.terms">
        <h2>Terms & conditions</h2>
        <p>{{ estimate.terms }}</p>
      </div>
      <div v-if="estimate.remarks">
        <h2>Additional notes</h2>
        <p>{{ estimate.remarks }}</p>
      </div>
    </section>

    <footer class="acceptance-block">
      <p>Please sign below to confirm acceptance of this quotation.</p>
      <div>
        <span>Customer name</span>
        <span>Signature</span>
        <span>Date</span>
      </div>
    </footer>
  </article>
</template>

<style scoped>
.estimate-print-document {
  background: #fff;
  color: #171717;
  display: none;
  font-family: Georgia, serif;
  font-size: 11pt;
  line-height: 1.45;
}

.document-header {
  align-items: flex-start;
  border-bottom: 2px solid #1f4d43;
  display: flex;
  gap: 24px;
  justify-content: space-between;
  padding-bottom: 16px;
}

.document-header h1 {
  font-size: 24pt;
  line-height: 1.1;
  margin: 0;
}

.document-header p {
  color: #454545;
  margin: 6px 0 0;
}

.document-number {
  display: grid;
  gap: 6px;
  margin: 0;
  min-width: 165px;
}

.document-number div,
.specification-block dl div {
  display: flex;
  gap: 16px;
  justify-content: space-between;
}

.document-number dt,
.specification-block dt {
  color: #555;
}

.document-number dd,
.specification-block dd {
  font-weight: 600;
  margin: 0;
  text-align: right;
}

.customer-block,
.specification-block {
  margin-top: 22px;
}

.estimate-print-document h2 {
  font-size: 11pt;
  margin: 0 0 8px;
}

.customer-block p,
.terms-block p {
  margin: 2px 0;
  white-space: pre-line;
}

.specification-block dl {
  display: grid;
  gap: 6px 18px;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  margin: 0;
}

.quote-table {
  border-collapse: collapse;
  margin-top: 24px;
  width: 100%;
}

.quote-table th,
.quote-table td {
  border: 1px solid #b8c2bf;
  padding: 8px;
  text-align: left;
  vertical-align: top;
}

.quote-table th {
  background: #eef3f1;
  color: #1b312c;
  font-size: 9pt;
}

.quote-table .numeric {
  text-align: right;
  white-space: nowrap;
}

.item-remarks {
  color: #555;
  display: block;
  font-size: 9pt;
  margin-top: 3px;
  white-space: pre-line;
}

.totals-block {
  margin: 16px 0 0 auto;
  max-width: 290px;
}

.totals-block div {
  display: flex;
  justify-content: space-between;
  padding: 4px 0;
}

.grand-total {
  border-top: 1px solid #1f4d43;
  font-size: 13pt;
  margin-top: 5px;
  padding-top: 8px !important;
}

.terms-block {
  display: grid;
  gap: 14px;
  margin-top: 26px;
}

.terms-block p {
  color: #333;
}

.acceptance-block {
  margin-top: 44px;
  page-break-inside: avoid;
}

.acceptance-block > div {
  display: grid;
  gap: 24px;
  grid-template-columns: 2fr 2fr 1fr;
  margin-top: 34px;
}

.acceptance-block span {
  border-top: 1px solid #555;
  padding-top: 6px;
}

@media print {
  .estimate-print-document {
    display: block !important;
  }

  .quote-table tr,
  .terms-block > div,
  .specification-block {
    break-inside: avoid;
  }
}
</style>
