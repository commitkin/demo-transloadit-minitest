require "digest"

task :test do
  # Only the 13 examples whose expected hashes changed in Transloadit PR 96.
  examples = [
    "must create steps", "must remember the options passed",
    "Transloadit::(ApiModel|Assembly|Step).*must produce Transloadit-compatible hash output",
    "must not wrap a hash step", "must replace body, headers, and status together",
    "must remember the parameters", "sends signed GET parameters",
    "form-encodes signed (POST|PUT|DELETE) payloads", "returns non-success responses"
  ]
  ARGV.replace(["--seed", "95", "--verbose", "--include", "/#{examples.join("|")}/"])
  ENV["COVERAGE"] = "0"
  ENV["TEST_NODE_PARITY"] = "0"
  $LOAD_PATH.unshift File.expand_path("test")
  Dir["test/unit/**/test_*.rb"].sort.each { |file| require_relative file }

  gem = Gem.loaded_specs.fetch("minitest")
  spec = $LOADED_FEATURES.find { |path| path.end_with?("/minitest/spec.rb") }
  abort "Unexpected Minitest" unless File.identical?(spec, File.join(gem.full_gem_path, "lib/minitest/spec.rb"))
  puts RUBY_DESCRIPTION
  puts "#{gem.full_name} loaded from #{spec}"
  puts "spec.rb sha256=#{Digest::SHA256.file(spec)}"
  puts "lock sha256=#{Digest::SHA256.file("Gemfile.lock")}"
end
