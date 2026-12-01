<!-- Feedback.svelte -->
<script lang="ts">
  import { Button } from "konsta/svelte";
  import { submitFeedback } from "./feedback.remote.ts";

  let status = $state<"idle" | "sending" | "sent" | "error">("idle");

  const field =
    "w-full rounded-[10px] border border-gray-200 bg-gray-50 px-3.5 py-3 text-[15px] text-gray-900 " +
    "placeholder:text-gray-400 outline-none transition " +
    "focus:border-[#7a5cfa] focus:bg-white focus:ring-3 focus:ring-[#7a5cfa]/15";
</script>

<section id="contact" class="w-full">
  <h2 class="mb-5 text-center text-2xl font-extrabold text-[#1a1030]">
    Send Us Your Feedback
  </h2>

  <form
    class="flex flex-col gap-4"
    {...submitFeedback.enhance(async ({ form, submit }) => {
      status = "sending";
      try {
        await submit();
        status = "sent";
        form.reset();
      } catch {
        status = "error";
      }
    })}
  >
    <div class="flex flex-col gap-1.5">
      <label for="name" class="text-sm font-semibold text-gray-600">Name</label>
      <input
        id="name"
        class={field}
        {...submitFeedback.fields.name.as("text")}
        placeholder="Enter your name"
        required
      />
    </div>

    <div class="flex flex-col gap-1.5">
      <label for="message" class="text-sm font-semibold text-gray-600"
        >Message</label
      >
      <textarea
        id="message"
        class="{field} min-h-28 resize-y"
        {...submitFeedback.fields.message.as("text")}
        placeholder="Write your feedback or questions..."
        required
      ></textarea>
    </div>

    <div class="flex justify-end">
      <Button
        type="submit"
        rounded
        class="!w-auto !bg-[#7a5cfa] px-6"
        disabled={status === "sending"}
      >
        <span class="inline-flex items-center gap-2">
          {#if status === "sending"}
            Sending...
          {:else if status === "sent"}
            Sent Successfully!
            <i class="f7-icons text-xl">checkmark_circle_fill</i>
          {:else if status === "error"}
            Try Again
          {:else}
            Send Feedback
            <i class="f7-icons text-xl">paperplane_fill</i>
          {/if}
        </span>
      </Button>
    </div>
  </form>
</section>
